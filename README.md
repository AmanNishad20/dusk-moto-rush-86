# Dusk Moto Rush '86

**Dusk Moto Rush '86** is a fast-paced, endless 3D retro motorcycle racer set on a neon-lit highway. Ride into the sunset, dodge traffic, collect coins, activate power-ups, complete missions, and unlock a garage of superbikes.

Built as a single-page browser game with [Three.js](https://threejs.org/) and vanilla JavaScript.

## Features

- Procedurally generated dusk canyon highway
- Endless traffic-based racing with increasing difficulty
- Coins, near-miss combos, missions, and persistent high scores
- Nitro, shield, coin magnet, and slow-motion power-ups
- Six unlockable motorcycle styles with performance bonuses
- Keyboard, touch-button, swipe, and device-tilt controls
- Adjustable graphics presets and customizable touch controls
- Optional engine and effect audio

## Play

Open `index.html` directly in a modern browser, or serve the repository locally:

```bash
python3 -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

An internet connection is required for the first load because Three.js is delivered through the jsDelivr CDN:

```text
https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
```

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer left | `A` or `Left Arrow` | Left button or swipe |
| Steer right | `D` or `Right Arrow` | Right button or swipe |
| Brake | `S` or `Down Arrow` | Brake button or swipe down |
| Accelerate | `W` or `Up Arrow` | Available through game controls |
| Nitro | `Space` or hold | Nitro button or swipe up |
| Pause / resume | `P` or `Escape` | Pause button |
| Restart | `R` | Restart button |
| Start from menu/game over | `Enter` | Ride now / restart button |

The game can also use device tilt when supported and enabled in Settings.

## Progress

The game saves the following information in browser `localStorage`:

- Best score and collected coins
- Unlocked and selected bikes
- Mission progress
- Graphics, audio, and control settings

Use the Settings menu to change quality presets, performance displays, sound, touch layout, swipe controls, and tilt sensitivity.

## Project Structure

```text
.
├── index.html  # Game markup, styles, Three.js scene, and game logic
├── LICENSE     # Apache License 2.0
└── README.md
```

## Browser Support

Use a current version of Chrome, Firefox, Edge, or Safari with WebGL and JavaScript enabled. Device tilt support may require an HTTPS origin or `localhost` and explicit sensor permission.

## License

This project is licensed under the [Apache License 2.0](LICENSE).
