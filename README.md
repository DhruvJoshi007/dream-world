# Dream World

A gesture-controlled magic open-world game that runs in the browser. Protect the people of Lanternfold from monsters on the roads, in the Glimmer Caves and in the Hollow Crypt, casting spells with your hands through the webcam (hand tracking by MediaPipe, running locally in the browser) or with the keyboard.

## Play

Open `index.html` in Chrome or Edge and choose **Play with webcam**. If you serve the folder (for example `npx serve .` or GitHub Pages), any modern browser works. No video leaves your computer.

Controls: `W A S D` walk, `Shift` run, `Space` jump, `J` punch, drag the mouse to look, scroll to zoom.

**Moving with your body (webcam):** sit centred and hold still for a moment while the game learns your neutral position. Then lean toward the camera to walk, lean back to step back, and shift your head sideways to sidestep. Turn your head left or right to turn the view (nod up or down to look in first person). Swing both arms like a runner to walk, and swing them while leaning in to run. **Head steer** under the camera box turns this off and on, and turning it back on re-centres you.

**Punching:** make a fist and jab it toward the camera. Quick punches in a row build a combo. A fist held still still casts Stonewake.

- `F` switches to first person. You see two hands that copy your real hands from the webcam. In third person, the wizard's arms follow your hands.
- `B` opens the spellbook.
- `G` opens the Spell Forge, where you make your own spells (see below).

## Quests and the world

- **Quests** (top left): clear monsters from the roads, destroy the Crystal Golem in the Glimmer Caves, defeat the Bone Warden in the Hollow Crypt, and drive off raiders who attack the village every few minutes.
- **Routes:** the King's Road joins the castle, the village and the shrine. The Miner's Trail leads to the caves, and the Hollow Way and the Pilgrim Path lead to the crypt. Signposts mark each turn, and the minimap (top right) shows roads, places, monsters and villagers.
- **Caves and crypt:** walk into a glowing portal to go inside, and into the portal by the entrance to come back out.
- **Villagers** walk, work and talk aloud when you come close (turn this off with **Voices on/off**). Guards fight monsters. Your spells can hurt villagers too: kill one and the guards hunt you for two minutes.
- **Buildings break:** castle walls, towers, the keep and the village houses crack, tilt and collapse into rubble when your spells (or punches) hit them. They are rebuilt a few minutes later, once you are away.
- **Levels and loot:** every monster gives XP. Each level adds 15 health and 6% spell power, and heals you fully. Monsters sometimes drop hearts (+25 health) and purple power crystals that overcharge your spells by 35% for 20 seconds. Walk close to pick them up. Your level and opened chests are saved in this browser.
- **Treasure:** ten chests are hidden around the island. They sparkle gold when you are near and show as gold dots on the minimap. Open one by walking up to it for XP and loot.
- **Sky Wyrm:** every few minutes a dragon flies in and circles you, spitting fireballs. Its health bar shows at the top. It also swoops low and lands to breathe fire, and it burns buildings and trees. Beat it for lots of XP and loot.
- **Health:** monsters hurt you, and you heal when you stay out of a fight. If you fall, the villagers carry you back to the village.

## Magic circles and charging

Hold a spell's gesture (or its key) and a magic circle opens in front of you and under your feet. It grows and spins faster for up to two seconds, and the spell gets stronger the longer you hold. Let go to cast.

## Spell Forge

Press `G`. Pick an element (Fire, Ice, Storm, Earth, Life, Void, Light, Wind), a form, a spell (bolt, nova, beam, rain, wall, orbit) or a creation (castle, beast, pack, hero, black hole, storm cloud), a colour and a size. Then press **Record gesture** and hold any one-hand or two-hand pose in front of the camera. Your spell is saved in this browser, gets a key and a spellbook page, and casts whenever you make that pose.

Creations: **Castle** raises a fortress that shoots monsters for a minute. **Beast** summons a monster ally (Earth makes a golem, Ice or Void a spider, anything else a wolf), and **Pack** summons three smaller ones. **Hero** calls down a caped hero who fights beside you. **Black hole** swallows monsters, trees and buildings. **Storm cloud** chases monsters and strikes them with lightning.

## Spells

Press `B` in the game (or click **Open spellbook**) to read the in-game grimoire: every spell, how to shape it with your hands, its key and its recharge time.

### One hand (hold the pose to charge, drop it to cast)

| Gesture | Spell | Key |
|---|---|---|
| 🖐 Open palm | Ember Bolt: homing fireball | 1 |
| ☝️ Point up | Skyfork: lightning from the sky | 2 |
| ✌️ Peace sign | Frost Bloom: ring of ice spikes | 3 |
| ✊ Fist | Stonewake: line of rock pillars | 4 |
| 👍 Thumbs up | Featherlift: launch and glide | 5 |
| 🤟 Rock-on sign | Dreambloom: giant glowing flowers | 6 |
| 👎 Thumbs down | Starfall: meteor shower | 7 |
| 🌀 Index and middle fingers up, pressed together | Blink Step: teleport where you aim (hold longer to go farther) | T |
| 🤞 Index and middle fingers crossed | Endless Void: opens a domain of endless space; monsters inside freeze and are torn apart | Y |

### Hand motion

| Motion | Spell | Key |
|---|---|---|
| 💨 Fast sideways swipe | Gale Crescent: spinning blade of wind | 0 |
| 🗡 Fast diagonal slash with one open hand | Horizon Sever: cuts a line through space; everything along it splits, from monsters to walls and the ground | U |
| 👊 Fist jab toward the camera | Fist Strike: punch, with combos and knockback | J |

### Two hands

| Pose | Spell | Key |
|---|---|---|
| 🙌 Cup both hands together, hold to charge, then push toward the camera | Azure Surge: charged energy beam | hold 8 |
| 👐 Spread both hands wide until a blue and a red orb appear, then clap. Pinch your fingertips to the thumb to charge the purple orb, then flick them open to throw it | Void Collapse: purple singularity that carves a trench (bigger the longer you charge) | 9 |
| ☝️☝️ Both hands pointing up | Tempest Crown: eight lightning strikes around you | Z |
| ✊✊ Both fists | Titan Quake: shockwave ring with stone spikes | X |
| ✌️✌️ Peace sign with both hands | Whiteout Vortex: roaming snow tornado | C |
| 👍👍 Double thumbs up | Dawn Phoenix: a firebird sweeps through the shades | V |
| 🤟🤟 Rock-on sign with both hands | Aurora Ward: sky ribbons and a zapping shield | R |

Moving your hand left or right aims your spells.

## Built with

- [Three.js](https://threejs.org/) r128
- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/gesture_recognizer) gesture recognizer
