# Dream World

A gesture-controlled magic open-world game that runs in the browser. Walk a twilight island as a little wizard, and cast spells with your hands through the webcam (hand tracking by MediaPipe, running locally in the browser) or with the keyboard.

## Play

Open `index.html` in Chrome or Edge and choose **Play with webcam**. If you serve the folder (for example `npx serve .` or GitHub Pages), any modern browser works. No video leaves your computer.

Controls: `W A S D` walk, `Shift` run, `Space` jump, drag the mouse to look, scroll to zoom.

## Spells

Press `B` in the game (or click **Open spellbook**) to read the in-game grimoire: every spell, how to shape it with your hands, its key and its recharge time.

### One hand (hold the pose for about a quarter second)

| Gesture | Spell | Key |
|---|---|---|
| 🖐 Open palm | Ember Bolt: homing fireball | 1 |
| ☝️ Point up | Skyfork: lightning from the sky | 2 |
| ✌️ Peace sign | Frost Bloom: ring of ice spikes | 3 |
| ✊ Fist | Stonewake: line of rock pillars | 4 |
| 👍 Thumbs up | Featherlift: launch and glide | 5 |
| 🤟 Rock-on sign | Dreambloom: giant glowing flowers | 6 |
| 👎 Thumbs down | Starfall: meteor shower | 7 |

### Hand motion

| Motion | Spell | Key |
|---|---|---|
| 💨 Fast sideways swipe | Gale Crescent: spinning blade of wind | 0 |

### Two hands

| Pose | Spell | Key |
|---|---|---|
| 🙌 Cup both hands together, hold to charge, then push toward the camera | Azure Surge: charged energy beam | hold 8 |
| 👐 Spread both hands wide until a blue and a red orb appear, then clap | Void Collapse: purple singularity that carves a trench | 9 |
| ☝️☝️ Both hands pointing up | Tempest Crown: eight lightning strikes around you | Z |
| ✊✊ Both fists | Titan Quake: shockwave ring with stone spikes | X |
| ✌️✌️ Peace sign with both hands | Whiteout Vortex: roaming snow tornado | C |
| 👍👍 Double thumbs up | Dawn Phoenix: a firebird sweeps through the shades | V |
| 🤟🤟 Rock-on sign with both hands | Aurora Ward: sky ribbons and a zapping shield | R |

Moving your hand left or right aims your spells.

## Built with

- [Three.js](https://threejs.org/) r128
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/gesture_recognizer) gesture recognizer
