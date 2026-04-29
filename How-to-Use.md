# How to Use

End-to-end guide for running the Room Mapper system: hardware setup, backend, frontend, and using the dashboard.

## Prerequisites

- A BirdBrain **Finch 2.0** with a charged battery.
- The **BlueBird Connector** desktop app from BirdBrain Technologies, paired with the Finch.
- **Python 3.10+** with `pip`, and **Node.js 18+** with `npm`.
- A Bluetooth-capable computer (the BlueBird Connector talks to the Finch over BLE).

## 1. Hardware setup

1. Power on the Finch using the switch on its underside.
2. Open the **BlueBird Connector** desktop app.
3. Pair the Finch and click **Connect** so it appears on **Port A**. The backend hardcodes port A.
4. Confirm the tail LED illuminates briefly — this indicates the firmware is responsive.

If the Finch is not connected when you start the backend, `python app.py` will hang silently inside the Finch constructor (the BLE call ignores Ctrl+C). Always make sure the BlueBird Connector shows the Finch as connected first.

## 2. Backend (Flask + Socket.IO)

From `Project Files/backend`:

```powershell
python -m pip install -r requirements.txt
python app.py
```

When you see `Running on http://127.0.0.1:5000`, the backend is up and waiting for the dashboard. The server stays running until you press Ctrl+C; that's expected.

Optional: if `python -m pip` reports "no module named pip", run `python -m ensurepip --upgrade` once and try again.

## 3. Frontend (React + Vite)

From `Project Files/frontend`:

```powershell
npm install
npm run dev
```

Open the URL Vite prints (typically `http://127.0.0.1:5173`). The Status panel should flip from "Disconnected" to "Connected" once both processes are running.

If your backend isn't on the default `http://127.0.0.1:5000`, set `VITE_BACKEND_URL` before `npm run dev`:

```powershell
$env:VITE_BACKEND_URL="http://<your-host>:5000"
npm run dev
```

## 4. Using the dashboard

The dashboard has five panels: **Status**, **Telemetry**, **Controls**, **Room Map** (grid), and **Live Room Map** (chart).

### Automatic Navigation

1. Click **Automatic Navigation** in the Controls panel.
2. Click **Start**. The Finch will approach the nearest wall, align parallel to it on the right, and walk the perimeter using a wall-following strategy. Anchors are dropped at every cruise step and at every corner.
3. Click **Stop** to halt mid-run. The finch finishes its current motion within one cruise (~60 cm), then exits the loop. The Status panel will report `automatic navigation halted`.
4. Click **Reset** to clear the map and start fresh.

The chart's blue line shows the Finch's trajectory in centimeters; the red line connects the wall anchors in the order they were recorded, approximating the room outline.

### Manual Navigation

1. Click **Manual Navigation** in the Controls panel.
2. Use the arrow buttons (↑ ↓ ← →) to drive the Finch in 10 cm steps and 90° turns.
3. Click **Scan Anchor** to drop a wall anchor at the current scan target. Manual driving does not auto-drop anchors — only this button does.

Pressing any manual command while auto-nav is running will pre-empt it: the Status panel reports `manual override — auto nav stopped`, then your command runs.

### Save Map / Load Map

- **Save Map** downloads the current trajectory and anchor list as a timestamped JSON file (e.g. `room_map_2026-04-28_17-32-09.json`) to your browser's default Downloads folder.
- **Load Map** opens a file picker. Pick a saved JSON file and the dashboard will replace its current map with the loaded data. The finch's physical pose is *not* affected — this only restores the visualization.

The format is symmetrical: a Save Map → Load Map round-trip is lossless. The backend also continuously writes a `room_map.json` snapshot to its working directory (`Project Files/backend/room_map.json`), which you can load directly.

### Telemetry

Live readings from the Finch:

- **X / Y** — current finch position in grid coordinates
- **Path Points** — number of poses recorded in the current session
- **Temperature** — current ambient temperature in °C, polled by the tail-LED updater thread
- **Light Level** — kept for future use; the Finch 2 light sensors are non-functional on this hardware revision

## 5. Troubleshooting

- **`python app.py` hangs with no output and Ctrl+C does nothing.** The Finch constructor is blocked waiting for a BLE response. Kill the process from Task Manager (`Stop-Process -Force python`), confirm the Finch shows as connected on Port A in the BlueBird Connector, and re-run.
- **Frontend says "Disconnected" forever.** The backend is not running, or it failed to start. Check the backend terminal for an exception and that it printed `Running on http://127.0.0.1:5000`.
- **Vite import error: `Failed to resolve import "chart.js"`.** Run `npm install` in `Project Files/frontend` — the `chart.js` and `react-chartjs-2` deps were added after the initial install.
- **Backend error: `ModuleNotFoundError: flask` (or `flask_socketio`).** Run `python -m pip install -r requirements.txt` from `Project Files/backend`. If you have a virtualenv at the repo root (`.venv`), activate it first.
- **The Live Room Map chart shows path coordinates clamped at 0–19.** You're running an outdated frontend or backend. Restart `app.py` and hard-refresh the browser (Ctrl+Shift+R) to pick up the cm-scale `raw_path` field.
- **Temperature reads 0 forever.** The current backend reads the live temperature cached by the tail-LED updater thread. If the tail LED is also dark, the updater thread isn't running — restart `app.py`. If the tail glows but the panel is still 0, the page is stale; hard-refresh the browser.
- **The Stop button doesn't actually stop auto-nav.** The current backend threads a stop event into `navigateRoom` so this works. If you're seeing motion continue, restart `app.py` to pick up the latest code.

## 6. Files written at runtime

The backend writes a few files to its working directory (`Project Files/backend/`) as it runs. All are safe to delete between sessions:

| File | Contents |
| --- | --- |
| `anchors.csv` | Wall anchors, one `x,y` row per anchor in cm. |
| `path.csv` | finch trajectory, one `x,y` row per pose update in cm. |
| `room_map.json` | Combined snapshot of `{ path, anchors }` — the format the **Load Map** button expects. |
