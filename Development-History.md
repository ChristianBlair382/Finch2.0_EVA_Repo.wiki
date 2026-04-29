# Navigation Algorithm: Development History

This section documents the iterative development of the room-mapping navigation algorithm. The project followed an agile build-test-learn-refactor cycle, and every test on real hardware fed directly into the next iteration's design. What started as a simple wall-following loop ended up requiring four distinct redesigns before producing a stable mapping run.

## Iteration 1: Step-by-Step Wall Sampling

The first implementation took the most direct approach possible. The robot used the high-level BirdBrain primitives — `moveForward`, `turnLeft`, `turnRight` — to advance in small increments, pausing every few centimetres to scan the right-hand wall. The reasoning was straightforward: by sampling the wall continuously, the algorithm would always have a fresh, accurate fix on its position relative to the wall, with no chance for drift to accumulate between readings.

**Design goals**
- Maintain continuous awareness of wall position by re-scanning often.
- Use only the simplest, most reliable robot primitives.
- Keep the algorithm easy to reason about and debug.

### Sprint Review: First Live Test

The first run on real hardware exposed two problems that desk-side reasoning had missed:

1. **Turn under-rotation.** The Finch's commanded 90° turns came up short. Because the algorithm trusted `turnLeft(90)` to produce a true 90° rotation, orientation error compounded with every corner. After a handful of turns the robot was no longer parallel to any wall.
2. **Wall collisions.** Combined with the under-rotated turns, the frequent re-orientation meant the robot was nudging closer to the wall instead of running alongside it. After a few cycles it drove straight into the wall.

### Key Learning

The carpeted test surface was the root cause. Wheel slip on carpet made every turn slightly short, and because the algorithm turned often, every error compounded. **Frequent turning was the failure mode, not a robustness feature.** Trusting commanded rotation as ground truth turned out to be incompatible with how the hardware actually behaves on real-world surfaces.

## Iteration 2: Long-Cruise Geometric Mapping

The redesign inverted the original strategy. Instead of turning frequently to keep the robot snug against the wall, the robot now takes long forward cruises and *infers* wall position from its own pose plus a sideways distance reading. Rotation is treated as the expensive operation and avoided whenever possible.

**Core principles**
- **Minimise rotation.** Each turn introduces drift, so accumulate as little as possible. Big steps spend more time going straight and less time spinning.
- **Project, don't sample.** The robot's `(x, y, heading)` pose plus an ultrasonic reading is enough to compute a wall point in world coordinates via trigonometry. The robot does not need to be physically close to the wall to map it accurately.
- **Handle corners as distinct events.** Inward and outward corners produce opposite sensor signatures and demand opposite responses, so each gets its own branch.

### Inward Corners (front sensor trips)

When the front sensor detects an obstacle ahead during a cruise, the wall the robot was following has met another wall at an inside angle. Response: drop a wall anchor at the current position, turn left to the next cardinal heading, and resume.

### Outward Corners (right side opens up)

When a right-side scan returns a distance much larger than the expected wall offset, the wall has ended — an outward corner. Response: rotate through a sweep of scan angles to locate the next wall segment, drop anchors at the two closest scan points (in scan order, not distance order, so the traversal sequence stays intact), then turn right to the next cardinal heading.

### Sprint Review: Carpet Test, Round Two

The geometric redesign ran cleanly on hardwood, and on carpet it was a clear step up — the robot no longer drove into walls, and most maps closed within the return tolerance. **But the underlying carpet problem hadn't gone away.** Each individual turn still under-rotated; the algorithm just hid the symptom by turning less often. On rooms with more than four corners, where the cardinal-snap correction couldn't fully absorb the cumulative error, the map still drifted visibly.

### Key Learning

Reducing turn frequency was a worthwhile mitigation, but the real fix had to address turn fidelity itself. The hardware was systematically under-rotating; the software had to compensate, not just route around the problem.

## Iteration 3: Turn Scale Calibration

The next redesign introduced a `turnScale` multiplier — every commanded turn angle is multiplied by this factor before being sent to the motors. If the robot under-rotates by ~10% on carpet, a `turnScale` of 1.1 brings commanded turns back to true.

The hard part was choosing the right value. Hand-tuning per surface was fragile, so we built an automated calibration routine, `calibrateFloor()`:

1. Place the robot facing a wall.
2. Take an initial distance reading from the front sensor.
3. Issue a series of small (10°) commanded turns, sampling distance after each.
4. When the distance reading matches the initial reading again, the robot has (in theory) completed a full physical rotation.
5. Compute `turnScale = turn_count / 36` (since 36 commands of 10° equals 360° at unity scale).

This was elegant on paper. The wall distance acts as a fingerprint of pose; matching it again must mean the robot has come full circle. Whatever surface the robot is on, the calibration routine self-tunes to it.

### Sprint Review: Calibration Test

The calibration routine produced wildly inconsistent `turnScale` values across runs. Sometimes it terminated early, after far fewer turns than a real 360° would require. Sometimes it ran out of attempts entirely and refused to terminate at all. The output was unusable.

### Key Learning

The flaw was in the assumption that the ultrasonic distance sensor reports the distance to whatever is *directly ahead*. It doesn't. The sensor emits a wide ultrasonic cone, and the value it returns is the distance to the nearest reflector *anywhere in that cone* — which can shift abruptly as the robot rotates past corners, doorframes, or other features. The "same distance again" criterion fires at the wrong angles, or sometimes never fires within a true 360° because the sensor has switched reflectors mid-sweep.

A fingerprint-based termination condition needs a fingerprint that's actually unique. A single distance reading from a wide-cone sensor isn't.

## Iteration 4: PID Control (Current)

Every previous attempt had been open-loop: send a turn command, hope it produced the right rotation, trust the result. Iterations 1-3 were progressively more sophisticated attempts to make that open-loop command more accurate. Iteration 4 changed the question entirely — measure the actual rotation as it happens, and steer toward the target.

The implementation centres on `PIDFinchController` (in `Lib/PidController.py`), which provides three independent PID loops:

- **Heading-hold during forward motion.** While cruising, a PID loop continuously corrects steering to keep the robot pointed at the locked target heading. Drift is corrected within centimetres rather than accumulating across an entire straightaway.
- **Closed-loop turns.** `turnTo(targetHeading)` rotates in place, reading the actual heading every iteration, and stops when the error is within a small tolerance — regardless of how much commanded angle it took to get there.
- **Distance ramp for `driveStraight`.** A PID loop on encoder distance ramps the robot down to a clean stop at the target travel distance.

### Heading Source

The Finch's onboard compass turned out to be unreliable, so heading is derived from wheel encoders instead. `EncoderHeading` integrates the difference between left and right wheel travel, divided by an effective wheelbase, to compute rotation continuously. This sidesteps the broken compass entirely.

The wheelbase parameter is now the main calibration knob. On carpet, wheel slip causes the encoders to over-count rotation, so a slightly larger effective wheelbase (≈11.8 cm vs ≈10.5 cm on hardwood) makes the kinematic formula report less heading change per encoder tick, cancelling the over-count. `turnScale` from iteration 3 is kept around as a secondary trim, but the bulk of the surface compensation has moved into the wheelbase.

### Stiction Floor

Below a certain motor command, the wheels don't actually move from rest. A `MIN_MOTOR_OUTPUT` floor is applied to PID outputs so the controller can't talk itself into a stall when the error is small. Set it too low and the loop dies short of the target; set it too high and turns can't slow down at the end. A range of 8–12 has held up across the surfaces we've tested.

### Outcomes

- Turn accuracy is bounded by `TURN_TOLERANCE_DEG` (currently 2°), independent of surface.
- Heading drift during forward motion is actively corrected rather than passively accumulated.
- The same code runs cleanly on carpet and hardwood with only a wheelbase change. Detailed surface-tuning steps live in the *Tuning* section of the backend README.

## Agile Takeaways

- **Hardware reality kept rewriting our assumptions.** Every iteration's failure came from a hardware fact we hadn't yet appreciated: carpet wheel slip (iter 1), residual rotational drift even with fewer turns (iter 2), the ultrasonic beam cone (iter 3). None of these would have surfaced without running real tests on real surfaces.
- **Each iteration only solved part of the previous one's problem.** Iter 2 cut how often we had to turn but didn't fix turning. Iter 3 tried to fix turning open-loop but trusted a sensor that couldn't deliver. Iter 4 finally addressed the underlying control problem. **Partial fixes are still progress** — they shrink the search space for the next iteration.
- **Strategy reversals beat patches.** Going from "turn often to stay accurate" to "turn rarely to preserve accuracy" was a reversal. Going from "calibrate the open-loop command" to "close the loop on actual measurement" was another. **When patches keep failing in similar ways, the underlying approach is the thing that needs replacing.**
- **Splitting a problem into branches made each piece testable.** Inward vs outward corner logic, three independent PID loops, the wheelbase-vs-turnScale split — each separation made it easier to identify which piece was misbehaving when something went wrong.
