# SkyThread - Fuzzy-Logic Inspection Drone

A 3D browser-based drone flight simulator and live Mamdani fuzzy-logic visualizer built with Three.js for our **ISP568 (MAC2026)** group project.

**Live Demo:** [https://syntax166.github.io/FuzzyDrone/](https://syntax166.github.io/FuzzyDrone/)

## Overview

SkyThread simulates an autonomous inspection drone flying through checkpoints across three environments while showing every step of its fuzzy decision-making process in real time.

Instead of hard on/off thresholds, the drone evaluates sensor readings (obstacle distances, wind speed, gusts, altitude clearance, battery level, and heading error) using **Mamdani fuzzy inference**:

1. **Fuzzification** - Converts crisp sensor values into membership degrees (0 to 1) using trapezoidal membership functions.
2. **Rule Evaluation** - Evaluates **111 IF-THEN rules** across **6 modules** using `MIN` for `AND` antecedents and `MAX` for output aggregation.
3. **Defuzzification** - Computes the **centroid** of each aggregated output set to produce smooth control signals (steering, braking, climb rate, target speed, wind cap, return-to-home urgency, and autopilot authority).

### Fuzzy Rule Modules (23 Variables: 16 Inputs, 7 Outputs)

| Module | Name | Inputs | Outputs |
| --- | --- | --- | --- |
| **A** | Obstacle Avoidance | Front, Left, Right | Steer, Brake |
| **B** | Altitude & Clearance | Height above ground, Space above, Up/down speed | Climb |
| **C** | Speed Governor | Distance to checkpoint, Turn needed, Speed | Target speed |
| **D** | Wind Compensation | Wind, Gusts, Wind pushing | Speed limit (wind) |
| **E** | Energy Manager | Battery, Distance to home | Go-home urgency |
| **F** | Authority Arbiter | Crash danger, Pilot stick input | Autopilot help |

## Features

- **3 Game Modes:** Race vs AI Rival, Free Flight, and Autopilot Demo.
- **4 Drone Models:** Scout (balanced), Falcon (fast racer), Atlas (heavy wind-stable hexacopter), and Wasp (agile micro drone).
- **3 Environments:** Kuala Lumpur skyline, Kampung & Padi fields, and Offshore Oil Platform.
- **4 Weather Conditions:** Clear, Rain, Fog, and Night (affecting visibility, lighting, audio, and sensor range).
- **Live Fuzzy Dashboard & Test Lab:** Watch fuzzification graphs, active rules, and centroid outputs live, or override sensor inputs manually in the Test Lab.
- **Cinematic Replay:** Automatically records each flight for post-mission playback with multiple camera modes.
- **Web Audio Synth:** Procedural drone motors, ambient effects, and environment-specific background tracks with no external audio files required.

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Move (pitch / roll) | `W` `A` `S` `D` | Left Stick |
| Turn / Look | Arrow Keys | Right Stick |
| Ascend / Descend | `Space` or `E` / `Shift` or `Q` | `RT` or `RB` / `LT` or `LB` |
| Adjust Speed | `[` / `]` | D-Pad Down / Up |
| Toggle Autopilot | `T` | `A` |
| Angle / Acro Mode | `M` | `B` |
| Toggle Collision Assist | `G` | `X` |
| Respawn | `R` | `Y` |
| New Random Course | `N` | `R3` (double press) |
| Pause / Menu | `Esc` | `Start` |
| Toggle Sound | `V` | `Back` |
| Toggle Dashboard Panel | `H` | - |

## Running Locally

No build step is needed. Clone the repository and open `index.html` directly in any modern desktop browser (Chrome, Edge, or Firefox with WebGL enabled):

```bash
git clone https://github.com/Syntax166/FuzzyDrone.git
cd FuzzyDrone
```

Then double-click `index.html` (or serve the folder with any static file server).

## Project Team

- **Amar Hafiz bin Kamaludin** (2026345481) - Fuzzy logic design
- **Muhammad Irfan Muqri bin Abdul Manaf** (2026117093) - App and 3D game
- **Zuhaili Zakwan bin Zulhadi** (2026128469) - Market and SWOT
- **Muhammad Iqram Aliff bin Ismail** (2026116241) - Video and testing

**Course:** ISP568 (MAC2026)  
**Lecturer:** Ts. Mohd Hilal bin Muhammad
