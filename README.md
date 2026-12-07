# 🚀 Tranquility: Rocket Launch Simulator

Fly a heavy-lift two-stage rocket from the launch pad to a stable orbit, all in a single HTML file.

**[▶ Live demo](https://YOUR-USERNAME.github.io/tranquility-rocket-launch-simulator/)**

## Features

- **Full launch sequence:** 10-second countdown, engine ignition, liftoff and tower clearance.
- **Real orbital mechanics:** gravity, atmosphere, drag and orbital velocity. Your apoapsis and periapsis update live.
- **Max-Q and aerodynamic load:** pitch too hard in thick air and the rocket breaks up.
- **Stage separation:** burn out the first stage, separate it and fire the upper stage. The escape tower is jettisoned after that.
- **Autopilot or manual:** let the guidance computer fly a gravity turn, or control the pitch yourself for a higher score.
- **Time warp** for the long coast and circularisation burn.
- **Visuals:** procedural Earth with atmosphere glow, engine flames that expand with altitude, smoke trails, a launch pad with tower, and a Moon in the sky.
- **Scoring and best score** saved in your browser.
- **Mobile:** landscape mode with on-screen buttons.

## Goal

Reach an orbit with a periapsis above **120 km**.

## Controls

| Key | Action |
|---|---|
| Space | Start countdown / stage |
| W / S | Throttle up / down |
| A / D | Pitch (manual mode) |
| G | Autopilot on/off |
| T | Time warp |
| C | Change camera |
| Esc | Menu |
| M | Mute |

## Run it

1. Save the code as `index.html`.
2. Open it in a modern browser. It needs internet to load Three.js.

## Tech

Three.js · WebGL · vanilla JavaScript

## License

MIT
