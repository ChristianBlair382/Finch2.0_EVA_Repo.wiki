# Room Mapper Wiki

Welcome to the Room Mapper project wiki. This project uses a BirdBrain Finch 2.0 robot to autonomously map the perimeter of a room and stream the live map to a React web dashboard.

"Anything is possible" - PID Controller probably

## Pages

- **[How to Use](How-to-Use)** — Setup, running the system, and using the dashboard.
- **[Finch Capabilities](Finch-Capabilities)** — Reference for the hardware features the project uses.
- **[Requirements](Project-Requirements)** — Functional, non-functional, and stretch requirements.
- **[Development History](Development-History)** — The Agile development of the project

## Project members

- Christian Blair
- Armaan Yazdani
- William Chen

## At a glance

The Finch navigates along the walls of a room and records corner coordinates using a right-wall-following strategy. A PID controller keeps motion accurate on carpet, and live position and wall anchors are streamed over Socket.IO to a React frontend that renders the trajectory and room outline.

The backend is Flask + Flask-SocketIO, and the frontend is React + Vite + Chart.js. The Finch connects via the BirdBrain Technologies BlueBird Connector desktop app.

![Frontend Web App Example](Documentation/WebAppExample.png)
