# SUNDOWN — Open Roads

A self-contained, keyboard/touch-friendly open-world driving game built with Canvas 2D, HTML, CSS, and vanilla JavaScript. No build step or external assets are required.

## Run locally

Open `index.html` in a modern browser. For reliable local-storage behavior, you can also serve this folder with any static file server.

## Controls

- **W / ↑** — accelerate
- **S / ↓** — reverse / brake
- **A D / ← →** — steer
- **Space** — hard brake
- **M** — open / close the atlas
- **Esc** — close a panel or pause
- On touch screens, use the on-screen steering, brake, and throttle controls.

## Features

- Free-roam coast map with distinct districts, roads, tree cover, a lake, and collision boundaries
- Follow-camera driving with acceleration, reverse, off-road drag, and vehicle-specific handling
- Eight-checkpoint Coastline Sprint with a timed result and credits reward
- 26 persistent discoveries worth credits
- Four unlockable cars in the garage
- Minimap, full atlas, speedometer, district indicator, pause/resume, and local progress saving
- Responsive HUD and mobile touch controls

## Publish with GitHub Pages

This is a static site. Put `index.html` in the root of a GitHub repository, then enable **Settings → Pages → Deploy from a branch → main / (root)**. The resulting site will be served at `https://<your-account>.github.io/<repository>/` after GitHub finishes its first deployment.

## Notes

Progress is stored in the browser using `localStorage`. The game has no external assets or runtime dependencies.

MIT License — use and adapt freely.
