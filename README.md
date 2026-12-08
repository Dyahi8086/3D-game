# URAL-4320 3D Road Controller

A Three.js 3D driving web app featuring the **URAL-4320** truck model with touch and keyboard controls, switchable driving modes, and multiple camera angles.

## Features
* **Vehicle Controls:** Gas (Accelerator), Brake, Reverse, and Left/Right Steering.
* **Driving Modes:**
  * **Normal:** Balanced top speed, acceleration, and steering.
  * **Off-Road:** Higher torque/acceleration feel with lower top speed and strong braking.
  * **Turbo:** Higher top speed and faster acceleration.
* **Camera Views:** Switch between `CHASE`, `FRONT`, and `TOP` camera angles.
* **Mobile & Desktop Support:** Touch buttons for mobile screens plus `WASD` / Arrow keys / `Space` on desktop.
## Repository Structure
* `index.html` — Page layout, HUD controls, and Three.js driving logic.
* `style.css` — Mobile-first full-screen styling and control buttons.
* `game.js` — Additional/modular script file.
* `assets/ural-4320.glb` — 3D truck model file.

## Setup & GitHub Pages
1. Upload the 3D model file as `assets/ural-4320.glb` (or `ural-4320.glb` in the root folder).
2. Open **Settings → Pages** in the GitHub repository, select the `main` branch, and save to publish.

## 3D Model Credit
* **Model:** URAL-4320 (soviet-army truck) by `zhe_kan` on Sketchfab (CC-BY-4.0).
* 
