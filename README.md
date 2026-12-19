<div align="center">

# 🚇 Subway Rush: World Tour

### A 3D Endless Runner Across Seven Cities

[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
[![Three.js](https://img.shields.io/badge/Three.js-3D_Rendering-black?style=for-the-badge&logo=threedotjs)](https://threejs.org/)
[![HTML5](https://img.shields.io/badge/HTML5-Game_Interface-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Responsive_UI-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![License](https://img.shields.io/github/license/shahidazam2020-oss/Subway-Rush-World-Tour?style=for-the-badge)](LICENSE)

**Run the rails. Collect coins. Unlock cities. Beat your best score.**

[![Gameplay Preview](docs/images/gameplay.png)](docs/images/gameplay.png)

[🎮 Play Online](https://shahidazam2020-oss.github.io/Subway-Rush-World-Tour/) · [🌍 World Tour](#-world-tour) · [🕹️ Controls](#️-how-to-play) · [⚙️ Run Locally](#️-run-locally)

</div>

---

## 📊 Game Dashboard

| Game detail | Specification |
|---|---|
| 🎮 Genre | 3D endless runner |
| 🌍 Destinations | 7 unlockable city environments |
| 🏃 Runners | 3 characters |
| 🛤️ Tracks | 3 playable lanes |
| ⚡ Power-ups | 3 |
| 🎨 Graphics | Procedural low-poly 3D |
| 🔊 Audio | City-specific music and synthesized sound effects |
| 📱 Input | Keyboard and touch gestures |
| 💾 Progress | Saved locally in the browser |
| 🛠️ Build | No build step or package installation required |
| 📄 License | MIT for game code; see third-party notices |

## 📑 Table of Contents

- [About the Game](#-about-the-game)
- [World Tour](#-world-tour)
- [Gameplay Features](#-gameplay-features)
- [Power-ups](#-power-ups)
- [How to Play](#️-how-to-play)
- [Progress and Unlocks](#-progress-and-unlocks)
- [In-Game Screenshots](#-in-game-screenshots)
- [Run Locally](#️-run-locally)
- [Project Structure](#-project-structure)
- [Customize the Game](#-customize-the-game)
- [Deploy to GitHub Pages](#-deploy-to-github-pages)
- [Roadmap](#-development-roadmap)
- [Contributing](#-contributing)
- [Developer](#-developer)
- [License and Credits](#-license-and-credits)

---

## 🎮 About the Game

**Subway Rush: World Tour** is a browser-based 3D endless runner built with JavaScript and Three.js. Switch lanes, jump over barriers, roll under signs, and use ramps to reach train roofs.

Start in Islamabad and unlock six more cities as your best score increases. Each destination has its own landmarks, skyline, lighting, street decorations, weather effects, train colors, and music.

The game runs without a build step. Three.js is included in the repository for offline use through a local web server.

---

## 🌍 World Tour

Islamabad is available from the start. Your **best score** unlocks the remaining destinations.

| Destination | Country | Unlock score | In-game landmarks |
|---|---|---:|---|
| 🇵🇰 Islamabad | Pakistan | Start | Faisal Mosque, Margalla Hills |
| 🇬🇧 London | United Kingdom | 400 | Big Ben, London Eye, Tower Bridge |
| 🇹🇷 Ankara | Türkiye | 900 | Anıtkabir, Atakule |
| 🇸🇦 Riyadh | Saudi Arabia | 1,500 | Kingdom Centre, desert dunes |
| 🇦🇪 Dubai | United Arab Emirates | 2,300 | Burj Khalifa, skyline |
| 🇫🇷 Paris | France | 3,300 | Eiffel Tower, Parisian streets |
| 🇯🇵 Tokyo | Japan | 4,500 | Tokyo Tower, neon cityscape |

### 🇵🇰 Islamabad — Starting City

[![Islamabad gameplay](docs/images/islamabad.png)](docs/images/islamabad.png)

Faisal Mosque and the Margalla Hills frame the opening run, with green-and-white trains and tree-lined tracks.

### 🇬🇧 London — 400 Points

[![London gameplay](docs/images/london.png)](docs/images/london.png)

Run past London landmarks, double-decker buses, and rain-soaked streets.

### 🇹🇷 Ankara — 900 Points

[![Ankara gameplay](docs/images/ankara.png)](docs/images/ankara.png)

Explore a warm-toned cityscape inspired by Anıtkabir and Atakule.

### 🇸🇦 Riyadh — 1,500 Points

[![Riyadh gameplay](docs/images/riyadh.png)](docs/images/riyadh.png)

Race through a desert setting with dunes, palms, drifting dust, and a Kingdom Centre–inspired skyline.

### 🇦🇪 Dubai — 2,300 Points

[![Dubai gameplay](docs/images/dubai.png)](docs/images/dubai.png)

The Dubai skyline features a Burj Khalifa–inspired tower and glass high-rises.

### 🇫🇷 Paris — 3,300 Points

[![Paris gameplay](docs/images/paris.png)](docs/images/paris.png)

The Eiffel Tower overlooks streets lined with low-rise, Haussmann-style buildings.

### 🇯🇵 Tokyo — 4,500 Points

[![Tokyo gameplay](docs/images/tokyo.png)](docs/images/tokyo.png)

Finish the tour in a neon-lit night scene with Tokyo Tower and colorful signs.

---

## ✨ Gameplay Features

| Feature | Description |
|---|---|
| 🏃 Endless running | Keep running as the game gradually increases speed. |
| 🛤️ Three-lane movement | Switch lanes to avoid obstacles and collect coins. |
| 🚆 Moving trains | Dodge trains or use ramps to reach their roofs. |
| 🦘 Jump and roll | Jump over red-and-white barriers and roll under yellow-and-black signs. |
| 🪙 Coin collection | Spend collected coins to unlock runners. |
| 🌆 City environments | Explore seven destinations with distinct scenery and soundtracks. |
| 🎵 Audio | Toggle sound in settings. |
| 📱 Responsive controls | Play with a keyboard or swipe gestures in portrait or landscape. |
| ⏸️ Pause and resume | Pause manually or let the game pause when the tab is hidden. |
| 🏆 Saved progress | Retain your best score, coin balance, selected runner, and sound setting in the browser. |

## ⚡ Power-ups

| Power-up | Effect |
|---|---|
| 🧲 Magnet | Pulls nearby coins toward the runner. |
| 👟 Super Sneakers | Increases jump height. |
| ✖️ Score ×2 | Doubles score accumulation while active. |

---

## 🕹️ How to Play

| Action | Keyboard | Touch |
|---|---|---|
| Move left or right | ← / → or A / D | Swipe left or right |
| Jump | ↑, W, or Space | Swipe up |
| Roll or fast-drop | ↓ or S | Swipe down |
| Pause | Esc or P | Tap the pause button |

### Avoiding obstacles

- **Red-and-white barrier:** Jump over it.
- **Yellow-and-black sign:** Roll underneath it.
- **Train:** Change lanes or use a gray ramp to reach the roof.
- **Train sides:** Two bumps within a few seconds end the run.

## 🏆 Progress and Unlocks

Coins unlock runners. Your best score unlocks cities. Progress is stored in the current browser, so it may not carry over to another device or browser.

---

## 🖼️ In-Game Screenshots

| Main menu | Runner selection |
|---|---|
| [![Main menu](docs/images/main-menu.png)](docs/images/main-menu.png) | [![Runner selection](docs/images/runner-select.png)](docs/images/runner-select.png) |
| **Gameplay HUD** | **Game-over statistics** |
| [![Gameplay HUD](docs/images/gameplay.png)](docs/images/gameplay.png) | [![Game-over statistics](docs/images/game-over.png)](docs/images/game-over.png) |

---

## 🛠️ Technology Stack

| Technology | Role |
|---|---|
| HTML5 | Game screens, HUD, and import map |
| CSS3 | Interface styling and responsive layouts |
| JavaScript ES modules | Game logic, input, physics, spawning, and saves |
| Three.js | 3D scenes, lighting, materials, and rendering |
| Web Audio API | Synthesized music and sound effects |
| localStorage | Browser-based progress and settings |

---

## ⚙️ Run Locally

You need a modern browser with WebGL support and a local HTTP server. Opening `index.html` directly from the file system will not work because the game uses ES modules.

### 1. Clone the repository

```bash
git clone https://github.com/shahidazam2020-oss/Subway-Rush-World-Tour.git
cd Subway-Rush-World-Tour
```

### 2. Start a local server

```bash
python -m http.server 8000
```

On systems where Python 3 is available as `python3`, use `python3` instead.

### 3. Open the game

Visit `http://localhost:8000` in your browser.

---

## 📂 Project Structure

```text
Subway-Rush-World-Tour/
├── index.html              # Game screens, HUD, and import map
├── css/
│   └── style.css           # Interface and responsive styling
├── src/
│   └── main.js             # World, physics, input, spawning, audio, and saves
├── assets/                 # Optional custom player model
├── vendor/
│   └── three/              # Bundled Three.js library
├── .nojekyll               # GitHub Pages configuration
├── LICENSE                 # Game code license
└── README.md               # Project documentation
```

---

## 🔧 Customize the Game

Edit `src/main.js` to adjust the game.

| Configuration | Purpose |
|---|---|
| `CONFIG` | Speed, acceleration, gravity, jump height, and roll duration |
| `CHARS` | Runner definitions |
| `PU` | Power-up definitions |
| `CITIES` | City settings, landmarks, music, and unlock scores |

### Use a custom 3D runner

1. Export a rigged GLB model with animation clips containing `run` or `walk`, `jump`, and `roll` in their names.
2. Save the model as `assets/player.glb`.
3. Set `playerModel: 'assets/player.glb'` in `CONFIG`.
4. Adjust the model height and rotation if needed.

---

## 🚀 Deploy to GitHub Pages

1. Open the repository’s **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select the `master` branch and `/ (root)` folder.
4. Save and wait for the deployment to finish.

The game’s expected address is:

`https://shahidazam2020-oss.github.io/Subway-Rush-World-Tour/`

---

## 🗺️ Development Roadmap

- [ ] Add a screenshot gallery for every city.
- [ ] Add a local high-score history.
- [ ] Expand runner customization.
- [ ] Introduce additional obstacle patterns.
- [ ] Add accessibility settings for motion and audio.
- [ ] Add automated tests for scoring and unlock thresholds.
- [ ] Document performance on desktop and mobile devices.

---

## 🤝 Contributing

Suggestions and pull requests are welcome.

1. Fork the repository and create a feature branch.
2. Make your changes and test them in a browser.
3. Check keyboard and touch controls if your change affects gameplay.
4. Submit a pull request describing what changed and how you tested it.

## 📄 License and Credits

The game code is available under the [MIT License](LICENSE). The bundled [Three.js license](vendor/three/LICENSE) applies to the vendored library.

The game’s artwork, landmarks, music, and sound effects are generated in code. This is an independent game and is not affiliated with a commercial endless-runner franchise.

---

## 👨‍💻 Developer

<div align="center">

### Shahid Azam

**MS Computer Science · Artificial Intelligence**

[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github)](https://github.com/shahidazam2020-oss)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shahid-azam-mughal-787b58235)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-Profile-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Shahid-Azam-5)

If you enjoy the game, consider giving the repository a ⭐.

[⬆ Back to top](#-subway-rush-world-tour)

</div>
