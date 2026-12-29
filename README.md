# AutoPilot

![CI](https://github.com/KHALEDNOAMAN/AutoPilot/actions/workflows/ci.yml/badge.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

An RC car controller for the ESP32, plus a browser simulator where the path planning and
steering control run end to end.

## What is in the repo

### ESP32 firmware (`firmware/`, C++, PlatformIO)

The firmware runs a fixed-rate loop with four modes:

| Mode | What it does |
| --- | --- |
| `LINE_FOLLOW` | Reads a 5-sensor line array, computes the line's position as a weighted average, and steers in proportion to it. |
| `OBSTACLE_AVOID` | Reads three ultrasonic sensors (front, left, right), filters each over its last 5 readings, and turns away from the closest obstacle. |
| `AUTONOMOUS` | Steers toward the next waypoint with a PID heading controller and brakes when the front sensor sees an obstacle. Scaffold only: it has no odometry yet, and its planner draws a straight line instead of running A*. |
| `MANUAL` | Coasts and waits for an external command. |

### Browser simulator (`simulator/`, TypeScript, React, Vite)

This is where the planning works in full:

- **A\* path planning** on a grid map, 8-connected, with walls as obstacles.
- **PID steering** that follows the planned path.
- **Car physics and simulated sensors**, so the same ideas can be tried without hardware.

## Architecture

```text
Firmware:   line sensors ──► proportional steering ──┐
            ultrasonic x3 ──► obstacle avoider ──────┼──► motor driver (speed, steering)
            waypoint + heading ──► PID ──────────────┘

Simulator:  grid map ──► A* ──► waypoints ──► PID steering ──► car physics ──► sensors
```

## Getting started

### Firmware

```bash
pip install platformio
pio run -d firmware              # build
pio run -d firmware -t upload    # flash an ESP32
```

### Simulator

```bash
cd simulator
npm install
npm run dev      # opens on http://localhost:5173
```

## Project structure

```text
AutoPilot/
├── firmware/     ESP32 code: modes, sensors, motor driver, PID
├── simulator/    TypeScript simulator: A*, PID, car physics, sensors
└── docs/         wiring, PID tuning and design notes
```

## Roadmap

- [ ] Odometry (wheel encoders) so `AUTONOMOUS` mode knows where the car is
- [ ] Port the simulator's A* to the firmware planner
- [ ] PID instead of proportional steering in `LINE_FOLLOW`
- [ ] Camera-based lane detection (`docs/lane_detection_pipeline.md` is the plan, not code yet)

## License

MIT
