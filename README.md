<div align="center">

<img src="Assets/banner.png" alt="2D Platformer: Welcome Home" width="100%"/>

<br/>

[![Status: Complete](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Module](https://img.shields.io/badge/CM1005-Introduction%20to%20Programming%20I-ff90c0?style=for-the-badge)]()
[![Assessment](https://img.shields.io/badge/Assessment-Final-ff90c0?style=for-the-badge)]()

[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)]()
[![p5.js](https://img.shields.io/badge/p5.js-ED225D?style=flat-square&logo=p5dotjs&logoColor=white)]()
[![p5.sound](https://img.shields.io/badge/p5.sound-Audio-ED225D?style=flat-square)]()
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)]()

**A side-scrolling night-time platformer where every mountain, crystal, enemy and heart is drawn in code.**<br/>
Cross the canyons, climb the crystal platforms, dodge the patrols and bring all six diamonds home.

[Gameplay](#-gameplay) •
[The Level](#%EF%B8%8F-the-whole-level) •
[Features](#-features) •
[How It Works](#%EF%B8%8F-how-it-works) •
[Play It](#-play-it)

</div>

<br/>

## 🎮 Gameplay

<div align="center">
<img src="Assets/gameplay-highlights.webp" alt="Gameplay highlights: climbing crystal platforms, collecting diamonds and reaching the Welcome Home banner" width="100%"/>
<sub><i>Real gameplay, recorded frame by frame from the game itself: the crystal-platform climb, a double diamond above a patrolling enemy, and the finish.</i></sub>
<br/><br/>

🎬 **[Watch the full winning run (24 s · 1024×576 · 60 fps)](Assets/gameplay-full-run.mp4)**

</div>

<br/>

## ✦ At a Glance

<table>
<tr>
<td align="center" width="16%"><h3>💎 6</h3><sub>diamonds<br/>to collect</sub></td>
<td align="center" width="16%"><h3>❤️ 3</h3><sub>lives with<br/>beating hearts</sub></td>
<td align="center" width="16%"><h3>⛰️ 7</h3><sub>deadly<br/>canyons</sub></td>
<td align="center" width="16%"><h3>🔷 14</h3><sub>crystal<br/>platforms</sub></td>
<td align="center" width="16%"><h3>🥷 7</h3><sub>patrolling<br/>enemies</sub></td>
<td align="center" width="16%"><h3>🧍 6</h3><sub>character<br/>poses</sub></td>
</tr>
</table>

<br/>

## 🗺️ The Whole Level

<div align="center">
<img src="Assets/level-route.png" alt="The entire level stitched into one panorama with the winning route traced in gold" width="100%"/>
<sub><i>The entire level, rendered from the game and stitched into one panorama. The gold line is a real winning route (all 6 diamonds, no lives lost), and the numbers mark each diamond pickup.</i></sub>
</div>

<br/>

**🎯 Objective:** collect all **6 diamonds**, then reach the **Welcome Home** banner. The banner only accepts you once your score reads 6/6.

**💀 You lose a life by:** falling into a canyon, or touching a patrolling enemy. Lose all three and it's *Mission Failed*.

<br/>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

**🏃 Character & Movement**
- Six hand-drawn stick-figure poses: standing, walking left and right, jumping left, right and forward
- Instant 170 px jump with 4 px-per-frame gravity
- Side-scrolling camera that keeps the hero centred

**🔷 World**
- Gradient night sky with a field of 1,000 stars and drifting clouds
- Low-poly mountains, glowing street lamps, pink crystal platforms
- A translucent background redraw that leaves soft motion trails

</td>
<td width="50%" valign="top">

**⚔️ Challenge**
- 7 canyons, from a 150 px hop to 1,100 px gaps you can only cross by platform
- 7 enemies on patrol routes, including one guarding the high ground
- Diamonds placed on platforms, so every one is a mini-puzzle

**🔊 Polish**
- Background music, plus jump, diamond and death sound effects
- Glowing diamonds and HUD with canvas shadow blur
- Pulsing pixel-heart life counter
- *Mission Accomplished* / *Mission Failed* end screens in custom fonts

</td>
</tr>
</table>

<br/>

## 🕹️ Controls

| Action | Keys |
|---|---|
| Move left | <kbd>←</kbd> or <kbd>A</kbd> |
| Move right | <kbd>→</kbd> or <kbd>D</kbd> |
| Jump | <kbd>Space</kbd>, <kbd>↑</kbd> or <kbd>W</kbd> |

> [!TIP]
> Background music starts on your first key press, because browsers block audio until you interact with the page.

<br/>

## ⚙️ How It Works

```mermaid
flowchart LR
    P["preload()<br/>sounds + fonts"] --> S["setup()<br/>canvas 1024×576<br/>build level"]
    S --> D["draw() loop"]
    D --> B["🌌 scene.js<br/>sky · stars · mountains<br/>clouds · lamps"]
    D --> W["🌍 world<br/>canyons · diamonds<br/>platforms · enemies"]
    D --> C["🧍 character.js<br/>pose by state"]
    D --> H["❤️ template.js<br/>score + hearts HUD"]
    D --> X["📐 physics<br/>gravity · platforms<br/>canyon falls"]
    K["⌨️ keyPressed /<br/>keyReleased"] --> X
    X --> G["🏁 gameover.js<br/>lives · reset · win"]
```

<details>
<summary><b>📐 The physics, in numbers</b></summary>
<br/>

| Rule | Value |
|---|---|
| Walking speed | 5 px per frame |
| Jump | instant lift of 170 px, only when grounded |
| Gravity | fall of 4 px per frame until landing |
| Platform landing window | character within 10 px above the platform's surface |
| Canyon fall | 10 px per frame, and a life is lost once off-screen |
| Diamond pickup radius | 30 px |
| Enemy contact radius | 40 px |
| Win condition | within 10 px of the banner **and** 6/6 diamonds |

</details>

<details>
<summary><b>🗂️ Code tour</b></summary>
<br/>

| File | Responsibility |
|---|---|
| `sketch.js` | Globals, asset preloading, level layout, the main `draw()` loop, physics and keyboard input |
| `scene.js` | Gradient sky, star field, mountains, clouds, street lamps and background music |
| `character.js` | Six stick-figure poses, chosen from the movement state |
| `platform.js` | Crystal platforms built with a factory function, plus landing detection |
| `enemy.js` | `Enemy` constructor: patrol motion, drawing and contact detection |
| `canyon.js` | Canyon drawing and fall detection |
| `collectable.js` | Diamond drawing, glow and pickup |
| `template.js` | HUD: diamond counter and pulsing hearts |
| `gameover.js` | `init()` reset, lives, the Welcome Home banner and end screens |

</details>

<br/>

## 🚀 Play It

```bash
git clone https://github.com/naveenlabs/2D-Platformer-Game.git
cd 2D-Platformer-Game/Project
python3 -m http.server 8000
```
Open **http://localhost:8000** and press any arrow key to start.

> [!IMPORTANT]
> Run it through a local server rather than double-clicking `index.html`. Browsers block the sound files and fonts when loaded from `file://`.

<br/>

## 📁 Repository Structure

```
2D-Platformer-Game/
├── Project/
│   ├── index.html
│   ├── sketch.js · scene.js · character.js · enemy.js · platform.js
│   ├── canyon.js · collectable.js · template.js · gameover.js
│   ├── p5.min.js · p5.sound.js
│   ├── Music/        BackGround · Jump · Diamond · Death (.mp3)
│   └── Fonts/        Bungee · Honk
├── Documentation/
│   └── Game Project Commentary.pdf
├── Assets/           README media (banner, gameplay, level map)
└── LICENSE
```

<br/>

## 📚 Documentation

📄 **[Game Project Commentary](Documentation/Game%20Project%20Commentary.pdf)**: the development journey, from first drawing functions to interactivity, game logic and audio integration.

## 👤 Author

**Dhanarasu Naveen** · BSc Computer Science, University of London (via SIM Singapore)

## 📝 License

Released under the [MIT License](LICENSE).

<div align="center">
<br/>
<sub>Built for <b>CM1005 Introduction to Programming I</b> (final) · BSc Computer Science, University of London</sub>
</div>
