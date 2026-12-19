# Subway Rush: World Tour

Created and developed by **Shahid Azam** ([GitHub](https://github.com/shahidazam2020-oss)).

A 3D endless runner for the browser, built with plain JavaScript and [three.js](https://threejs.org). No build step, no install, works offline.

<!-- Add screenshots to docs/ and link them here, e.g. ![Gameplay](docs/gameplay.png) -->

## World Tour

Seven destinations, each with its own palette, building style, landmark, street decor, train livery, weather and music: **Islamabad** (Faisal Mosque, Margalla Hills, flags), **London** (Big Ben, London Eye, Tower Bridge, double-decker buses, rain), **Ankara** (Anitkabir, Atakule), **Riyadh** (Kingdom Centre-style towers, dunes, palms, drifting dust), **Dubai** (Burj Khalifa-style tower, skyline), **Paris** (Eiffel Tower, low Haussmann-style blocks), **Tokyo** (Tokyo Tower, neon signs, night sky, petals). Islamabad is open from the start; the others unlock when your best score reaches 400, 900, 1500, 2300, 3300 and 4500.

## About the developer

The in-game **About** screen shows Shahid Azam's profile and links (GitHub, Portfolio, LinkedIn, ResearchGate, email). Only the details provided by the developer are shown.

## Features

- Three-lane running, jump, roll, fast-drop, ramps onto train roofs
- Speed ramps up the longer you survive; moving trains and barriers
- Power-ups: **Magnet** (pulls coins), **Super sneakers** (higher jumps), **Score x2**
- Three runners, unlocked with coins you collect
- Progress saved in the browser: best score, coin wallet, selected runner, sound setting
- Menu, runner select, settings, pause/resume, restart, game-over stats
- Keyboard and touch (swipe) controls, fullscreen, auto-pause when the tab is hidden
- Responsive: desktop, tablet, Android and iPhone, portrait and landscape

## How to play

| Action | Keyboard | Touch |
|---|---|---|
| Change lane | Left/Right or A/D | Swipe left/right |
| Jump | Up, W or Space | Swipe up |
| Roll / fast-drop | Down or S | Swipe down |
| Pause | Esc or P | Pause button |

Red-white barriers: jump. Yellow-black signs: roll. Trains: change lane or ride a grey ramp onto the roof. Bumping a train's side twice in a few seconds ends the run.

## Run locally

ES modules need a server (double-clicking `index.html` won't work):

```bash
python3 -m http.server 8000   # or: npx serve .
```

Open <http://localhost:8000>.

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository (the `.nojekyll` file is already included).
2. Go to **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
3. After about a minute the game is live at `https://<username>.github.io/<repo>/`.

## Project structure

```
index.html        screens, HUD, import map
css/style.css     all styling and responsive rules
src/main.js       game: world, spawning, physics, input, power-ups, UI wiring, saves
vendor/three/     three.js (MIT), vendored for offline use
assets/           optional custom player.glb
```

## Customising

- Tuning (speed, gravity, jump height, etc.): `CONFIG` at the top of `src/main.js`.
- Runners: edit the `CHARS` array. Power-ups: the `PU` table.
- Custom 3D character: export a GLB with run/jump/roll clips, save it as `assets/player.glb`, and set `playerModel: 'assets/player.glb'` in `CONFIG`.

## Technologies

HTML5, CSS3, JavaScript (ES modules), three.js, Web Audio API (synthesised sound effects), localStorage.

## Credits and licenses

- Game code: MIT (see `LICENSE`).
- three.js: (c) three.js authors, MIT (`vendor/three/LICENSE`).
- All art, landmarks (simplified low-poly interpretations) and music/sound are generated in code; no third-party assets are used.
- Original game with its own name and characters; not affiliated with any commercial endless-runner franchise.
