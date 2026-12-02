# Dream World

A gesture-controlled magic open-world game that runs in the browser. Walk a twilight island as a little wizard, and cast spells with your hands through the webcam (hand tracking by MediaPipe, running locally in the browser) or with the keyboard.

## Play

Open `index.html` in Chrome or Edge and choose **Play with webcam**. If you serve the folder (for example `npx serve .` or GitHub Pages), any modern browser works. No video leaves your computer.

Controls: `W A S D` walk, `Shift` run, `Space` jump, drag the mouse to look, scroll to zoom.

## Spells

| Gesture | Spell | Key |
|---|---|---|
| 🖐 Open palm | Ember Bolt (homing fireball) | 1 |
| ☝️ Point up | Skyfork (lightning) | 2 |
| ✌️ Peace sign | Frost Bloom (ice spikes) | 3 |
| ✊ Fist | Stonewake (rock pillars) | 4 |
| 👍 Thumbs up | Featherlift (launch and glide) | 5 |
| 🤟 Rock-on sign | Dreambloom (giant flowers) | 6 |
| 👎 Thumbs down | Starfall (meteor shower) | 7 |
| 🙌 Cup both hands together, hold, then push toward the camera | Azure Surge (charged energy beam) | hold 8 |
| 👐 Spread both hands wide, hold, then clap them together | Void Collapse (red + blue orbs fuse into a purple sphere that carves the ground) | 9 |

Moving your hand left or right aims your spells.

## Built with

- [Three.js](https://threejs.org/) r128
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/gesture_recognizer) gesture recognizer
