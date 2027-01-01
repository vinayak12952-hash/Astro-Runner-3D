# 🚀 ASTRO RUNNER 3D
### Deep Space Edition

An endless 3D space-running game built using **HTML, CSS, JavaScript and Three.js**. Navigate through a mysterious deep-space environment, dodge dangerous obstacles, collect crystals, unlock powerful equipment and beat your distance records.

---

## 🎮 About the Game

ASTRO RUNNER 3D is a 3D endless runner where players control a futuristic astronaut travelling through deep space.

The objective is simple: survive as long as possible, avoid obstacles, collect crystals and achieve the highest distance.

As the journey progresses, the game challenges players with different hazards and increasingly demanding gameplay.

---

## ✨ Features

### 1. Endless Runner Gameplay
- Continuous 3D running environment.
- Three-lane movement system.
- Jumping and fast-fall mechanics.
- Randomly generated obstacles and platforms.
- Increasing gameplay speed.
- Near-miss detection and combo rewards.

### 2. Deep Space Environment
- Deep Indigo Nebula atmosphere.
- 3D planetary environment.
- Dynamic lighting and fog.
- Animated star field.
- Space-themed visual effects.
- Biome transitions.

### 3. Crystal Collection System
- Collect crystals during gameplay.
- Earn crystals through successful runs.
- Track collected crystals through the HUD.
- Spend crystals in the in-game shop.

### 4. Armory & Power-Up Shop

The game features five unlockable power-ups, each with three upgrade tiers.

| Power-Up | Function |
|---|---|
| Hoverboard | Glide across empty space gaps. |
| Shield | Absorb hazard hits and prevent falling. |
| Jumper Boots | Perform powerful jumps and triple jumps. |
| Teleporter | Warp forward to a safe location. |
| Jetpack | Provides additional aerial movement capabilities. |

Each power-up has its own upgrade costs and improved abilities.

### 5. Game Progression
- Best distance tracking.
- Persistent crystal balance.
- Unlockable equipment.
- Three-tier upgrade system.
- Save data using browser LocalStorage.
- New Best Record notification.

### 6. Game Interface
- Distance and best-score HUD.
- Crystal counter.
- Active power-up timers.
- Pause and resume functionality.
- Audio mute controls.
- Game-over screen.
- In-game shop interface.

### 7. CrazyGames SDK Integration
The game includes a CrazyGames SDK v3 integration with:
- Gameplay start and stop notifications.
- Rewarded advertisement support.
- Ad-related audio management.
- Offline fallback for local testing.

---

## 🕹️ Controls

### Keyboard Controls

| Key | Action |
|---|---|
| A / ← | Move Left |
| D / → | Move Right |
| W / ↑ / Space | Jump |
| S / ↓ | Fast Fall |
| P / Esc | Pause Game |

### Mobile Controls

The game supports touchscreen swipe controls.

| Gesture | Action |
|---|---|
| Swipe Left | Move Left |
| Swipe Right | Move Right |
| Swipe Up | Jump |
| Swipe Down | Fast Fall |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Game structure |
| CSS3 | Interface and visual styling |
| JavaScript | Game logic and mechanics |
| Three.js (r128) | 3D rendering and environment |
| WebGL | Hardware-accelerated graphics |
| LocalStorage | Persistent game progress |
| CrazyGames SDK v3 | Platform integration |

---

## 📂 Project Structure

Currently, the game is implemented as a single HTML file.

```text
ASTRO-RUNNER-3D/
│
└── index.html
```

The HTML file contains:
- Game interface and layout.
- CSS styling and animations.
- Three.js scene and 3D objects.
- Character and environment creation.
- Gameplay mechanics.
- Power-up and upgrade systems.
- Save/load functionality.
- Event handling and controls.

---

## 🚀 How to Run

### Method 1: Open Directly

1. Download or clone the project.
2. Locate `index.html`.
3. Open it using a modern web browser.
4. Wait for the external libraries to load.
5. Press **LAUNCH** to start playing.

### Method 2: Using VS Code

1. Open the project folder in Visual Studio Code.
2. Open `index.html`.
3. Run it using the Live Server extension.
4. Open the provided local address in your browser.

**Note:** An internet connection is required to load the externally hosted Three.js library and CrazyGames SDK. The game includes fallback handling for situations where the CrazyGames SDK is unavailable.

---

## 💾 Save System

Game progress is stored locally in the browser using LocalStorage.

The save system maintains:

- Best distance record.
- Available crystals.
- Unlocked power-ups.
- Power-up upgrade levels.

**Important:** Clearing browser storage or using a different browser/device may remove or separate saved progress.

---

## 🌌 Game Objective

Your mission is to travel as far as possible through deep space.

Avoid obstacles, navigate dangerous gaps, collect crystals and upgrade your equipment to improve your survival.

**How far can you travel before your mission ends?**

---

## 📌 Project Information

**Project Name:** ASTRO RUNNER 3D  
**Edition:** Deep Space Edition  
**Genre:** 3D Endless Runner  
**Platform:** Web Browser  
**Rendering Engine:** Three.js  
**Status:** Development Build

---

### Made with 🚀 and JavaScript.
