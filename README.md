# HOLOX — Spatial Control Interface

A responsive, browser-based 3D interface with an electric-cyan visual identity.

## Features
- Interactive Three.js Core, Planet, and Torus scenes.
- Mouse and touch drag rotation.
- Optional MediaPipe hand tracking with pinch-to-grab rotation.
- YouTube embedded player with play and pause controls.
- Responsive layout and fullscreen mode.

## Run
Serve this repository over HTTPS or from localhost, then open index.html in a modern browser. Camera permissions require a secure context; opening the file directly may block ES modules or camera access.

## Controls
| Input | Action |
|---|---|
| Mouse or finger drag | Rotate the 3D object |
| Pinch thumb and index finger | Grab and rotate |
| Release pinch | Release the object |
| Core / Planet / Torus | Switch object |
| Reset View | Reset rotation |
| Enable Camera | Start or stop hand tracking |

## Notes
Three.js and MediaPipe Tasks Vision load from jsDelivr. The hand-landmarker model downloads when camera tracking starts. YouTube playback uses the official embedded player and depends on YouTube availability and embedding settings. HOLOX is a hologram-inspired on-screen interface, not a true free-space hologram. This front-end prototype does not yet pair two phones or run as a native Android app.
