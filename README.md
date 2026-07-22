# 🏎️ Highway Racer
<img width="1049" height="572" alt="image" src="https://github.com/user-attachments/assets/bf218493-8461-470b-97c8-220ed78875d8" />

A realistic 2D endless arcade highway racing game and simulator built with **React, TypeScript, HTML5 Canvas**, and featuring a full **standalone single-file Python Pygame engine (`main.py`)**.

Experience dynamic car physics, drifting mechanics, AI traffic, nitro boosts, synthesized audio, and dynamic weather cycles—all in one place!

---

## 🌟 Key Features

* **Dual Implementation**: Play instantly in your web browser via HTML5 Canvas or run the standalone Python implementation.
* **Realistic Physics Engine**: Complete with acceleration curves, air drag resistance, friction, speed-sensitive steering, tire grip, and body tilt roll.
* **Dynamic AI Traffic**: Spawns 4 distinct vehicle types (*Sedans, SUVs, Heavy Trucks, and City Buses*) across 4 highway lanes with non-overlapping safety logic.
* **Dynamic Weather Cycle**: Automatic weather transitions between **Sunny**, **Rain** (reduced grip & road reflections), **Fog** (reduced visibility), and **Night** (illuminated headlight beams & street lamps).
* **Particle System**: Realistic visual feedback including tire smoke, exhaust flames during nitro boost, crash sparks, and weather effects.
* **Synthesized Audio Engine**: Built-in procedural sound generator for engine hums, tire squeals, crashes, and horns—no external audio files required!
* **High Score Persistence**: Automatically tracks and saves top distance and high scores locally (`localStorage` in Web / `high_score.json` in Python).

---

## 🎮 Game Controls

| Action | Keyboard Key | Virtual / Touch Control |
| :--- | :--- | :--- |
| **Accelerate** | `W` or `Up Arrow` | **GAS** Button |
| **Brake / Reverse** | `S` or `Down Arrow` | **Brake** Button |
| **Steer Left** | `A` or `Left Arrow` | `◀` Button |
| **Steer Right** | `D` or `Right Arrow` | `▶` Button |
| **Handbrake Drift** | `Spacebar` | **Handbrake** Button |
| **Nitro Boost** | `Left Shift` / `Right Shift` | **Nitro** Button |
| **Sound Horn** | `H` | — |
| **Pause / Resume** | `ESC` | — |

---

## 🚀 Running the Web Arcade Locally

### Prerequisites

* [Node.js](https://nodejs.org/) (v18 or higher recommended)
* `npm` or `yarn`

### Setup Instructions

1. **Clone or download the project**
2. **Install dependencies**:
   ```bash
   npm install
