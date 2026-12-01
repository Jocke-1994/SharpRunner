# SharpRunner

[![CI](https://github.com/Jocke-1994/SharpRunner/actions/workflows/ci.yml/badge.svg)](https://github.com/Jocke-1994/SharpRunner/actions/workflows/ci.yml)

**A browser arcade game where you steer along generated tracks by timing your turns. Too early or too late, and you crash.**

**Play now:** [jocke-1994.github.io/SharpRunner](https://jocke-1994.github.io/SharpRunner/)

<p align="center">
  <img src="docs/images/menu.png" width="640" alt="SharpRunner main menu with buttons for start, tutorial, statistics, settings, about, support and log in, and a Swedish/English language switch.">
</p>

## About the game

About 95 levels across 8 difficulty tiers, from friendly Easy tracks to Brutal. Each tier has its own mechanics, look and colour.

| Difficulty | Levels | Speed | What's special |
|:---|---:|---:|:---|
| Easy | 15 | 180 px/s | Beginner friendly |
| Medium | 15 | 400 px/s | |
| Obstacle | 15 | 420 px/s | Jump over obstacles |
| Dynamic | 10 | 450 px/s | Smooth, curved tracks |
| Mindflip | 10 | 500 px/s | Sudden 180° turns |
| Tricky | 10 | 420 px/s | Hand-made patterns |
| Hard | 10 | 580 px/s | No guide circles |
| Brutal | 10 | 750 px/s | Extremely hard |

<p align="center">
  <img src="docs/images/track-dynamic.png" width="420" alt="A Dynamic level: a winding magenta track with guide circles at every turn.">
  <img src="docs/images/track-obstacle.png" width="420" alt="An Obstacle level: a straight white track with yellow obstacles to jump over.">
</p>

## Features

- **Tutorial** that walks new players through the controls step by step.
- **Statistics:** win streak, best streak, deaths and history per level.
- **Customisation:** 9 skin colours, a speed slider from 50 to 150 %, and fog of war.
- **Sound** synthesised in the browser with the Web Audio API.
- **Touch support,** so it plays on phones and tablets.
- **Swedish and English,** switchable from the menu.
- **Support form** for bug reports and feedback.

## Tech stack

| Part | Technology |
|:---|:---|
| **Game engine** | Vanilla JavaScript: game loop, physics, collision, particles |
| **Rendering** | Canvas API, with interpolation for smooth movement |
| **Sound** | Web Audio API |
| **Storage** | `localStorage` for settings and statistics |
| **Tooling** | Puppeteer script and a git hook that take screenshots after visual commits |
| **Hosting** | GitHub Pages, with CI in GitHub Actions |

There is no framework and no build step.

## Run locally

```bash
git clone https://github.com/Jocke-1994/SharpRunner.git
cd SharpRunner
```

Open `index.html` in a modern browser.

## Structure

```
SharpRunner/
├── index.html
├── css/style.css
├── js/
│   ├── constants.js   texts in both languages, skins
│   ├── audio.js       sound effects
│   ├── settings.js    settings and localStorage
│   ├── levels.js      track generation and levels
│   ├── particles.js   particle system
│   ├── ui.js          menus and screens
│   ├── game.js        start, fail and win
│   ├── physics.js     physics and collision
│   ├── render.js      canvas rendering
│   ├── main.js        game loop and input
│   └── support.js     support form
└── scripts/
    └── screenshot.js  automatic screenshots
```

## Team

Built by Joakim Rehn ([@Jocke-1994](https://github.com/Jocke-1994)) and Bozhidar Ivanov ([@b1-loop](https://github.com/b1-loop)).

## Contributing

`main` is protected, so all changes go through a pull request:

1. Create a branch: `git checkout -b feature-name`
2. Commit your changes
3. Push and open a pull request against `main`
