# Sky Logistics App

**Live app:** <https://caitlynrandels-del.github.io/AegisMesh/sky-logistics-app/>


A lightweight, browser-based prototype for an autonomous cognitive logistics mesh. The app visualizes a self-regulating logistics network with salience scoring, homeostatic feedback, reroute events, and adaptive decision traces.

## Overview

This project is a standalone simulation that models a logistics environment as an interactive mesh of nodes and edges. It is designed to demonstrate how a cognitive-style control loop might respond to congestion, demand spikes, and recovery conditions in a logistics network.

## Features

- Interactive mesh visualization with animated network edges
- Scenario controls for simulated disruptions and reset behavior
- Live metrics for homeostasis, salience, reroutes, and capacity
- Decision trace output that reflects the app's internal reasoning flow
- No build tooling or package installation required

## Project structure

- [index.html](sky-logistics-app/index.html) — app layout and UI panels
- [styles.css](sky-logistics-app/styles.css) — visual styling for the interface
- [app.js](sky-logistics-app/app.js) — simulation logic, animation, and event handling
- [package.json](sky-logistics-app/package.json) — minimal script entry for local serving

## Run locally

You can open [index.html](sky-logistics-app/index.html) directly in a browser, or serve the folder with a simple static server.

### Using Python

```bash
cd "c:/Users/caitl/OneDrive/Desktop/sky-logistics-app"
python -m http.server 8000
```

Then open http://localhost:8000/ in your browser.

### Using npm

```bash
cd "c:/Users/caitl/OneDrive/Desktop/sky-logistics-app"
npm start
```

## Notes

This prototype is intentionally self-contained and separated from broader Sky source materials, making it easy to run and explore independently.

## Copyright / License
Copyright (c) 2026 Caitlyn Connor Randels. All rights reserved.

Viewing and interacting with the site at https://ccrandels.com/ is permitted. Copying, modifying, redistributing, or reusing the code, design, data, or concepts (including Oroboro, Orb logic, Unified System, and RMF) without written permission is prohibited.
