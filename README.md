<div align="center">

<img src="assets/banner.svg" width="100%" alt="PLANTS VS ZOMBIES"/>

</div>

---

<div align="center"><sub>— TABLE OF CONTENTS —</sub></div>

&nbsp;[Overview](#overview) &nbsp;·&nbsp; [Architecture](#architecture) &nbsp;·&nbsp; [What Was Built](#what-was-built) &nbsp;·&nbsp; [Plants](#plants) &nbsp;·&nbsp; [Zombies](#zombies) &nbsp;·&nbsp; [Project Structure](#project-structure) &nbsp;·&nbsp; [Build & Run](#build--run) &nbsp;·&nbsp; [Controls](#controls) &nbsp;·&nbsp; [Team](#team)

---

## Overview

**PvZ: SFML Edition** is a full recreation of the PopCap tower defense classic, built from scratch in **C++ with SFML** for **CS2001: Object Oriented Programming** at **FAST NUCES Islamabad**.

Every mechanic — sun generation, card cooldowns, zombie wave configs, projectile collision, lawn mowers, save/load — was designed and implemented without a game engine. The project demonstrates real-world OOP: abstract base classes (`Plant`, `Zombie`, `levels`), factory objects (`PlantFactory`, `ZombieFactory`), and a 5-level polymorphism hierarchy, all running inside a live `1200×700` SFML game loop.

---

## Architecture

```
Plant (abstract)
├── Peashooter       — PeaBullet per shot
├── Repeater         — RepeaterBullet[2] per shot
├── Sunflower        — generates sun via moveSunForFlower()
├── Wallnut          — high-HP barrier, no attack
├── SnowPea          — SnowBullet per shot, slows zombies
└── CherryBomb       — area explosion via attackRange flag

Zombie (abstract)
├── normalZombie
├── footballZombie   — armored, high HP
├── dancingZombie    — spawns backup dancers
├── DolphinRiderZombie
└── flyingZombie

PlantFactory         — Sunflower[15], Peashooter[15], SnowPea[15],
                       Wallnut[15], CherryBomb[15], Repeater[15]

ZombieFactory        — zombie*[50]; level1zombie()...level5zombie()

levels (abstract)
└── level1 → level2 → level3 → level4 → level5 → level6

mainGame             — levels*[5]; game loop, card system,
                       sun economy, score, save/load
```

---

## What Was Built

### Game Loop & Field

- `1200×700px` window; 5×9 grid overlaid at `(300, 160)`
- `bool FIELD_GAME_STATUS[5][9]` tracks occupied cells
- `sf::Clock` drives sun generation, zombie movement, bullet travel
- `sf::Event` handles card selection, grid clicks, sun collection, pause

### Sun Economy

- Sunflowers call `moveSunForFlower()` periodically — sun entities fall and wait for click collection
- Suns also fall randomly from the sky
- `cardcheck()` enforces sun cost (`pesea`) and cooldown before plant placement is allowed

### Card System

- 9 card slots with cooldown tracking (`bool cardbutton[9]`)
- `createplant()` instantiates from `PlantFactory` into the clicked grid cell
- Each card checks sun cost against current `pesea` before activating

### Combat

- Each shooting plant holds its own bullet object(s): `PeaBullet`, `SnowBullet`, `RepeaterBullet[2]`
- Bullets traverse lanes rightward; hits decrement `zombieHealth`
- `CherryBomb` uses `attackRange` bool for 3-cell area damage
- Zombies set `isAttacking` / `plantInRange` flags when a plant is in reach

### Levels & Progression

- `ZombieFactory` exposes `level1zombie()` through `level5zombie()` for wave configs
- `checklevel()` on the `levels` object triggers advancement when `ZombieCount == 0`
- Main menu, instructions, options, and leaderboard — top-3 scores tracked across sessions

### Save / Resume

- `savegame(bool save)` serializes plant counts + level number to disk
- `readfromfile()` restores state on launch

---

## Plants

| Plant | Price | Attack |
|-------|-------|--------|
| Peashooter | 100☀ | `PeaBullet` — continuous single pea |
| Repeater | 200☀ | `RepeaterBullet[2]` — double pea per shot |
| Sunflower | 50☀ | None — generates sun periodically |
| Wallnut | 50☀ | None — high-HP barrier |
| Snow Pea | 175☀ | `SnowBullet` — slows zombies on hit |
| Cherry Bomb | 150☀ | Area explosion — 3-cell radius |

---

## Zombies

| Zombie | Class | Notes |
|--------|-------|-------|
| Normal | `normalZombie` | Standard walker |
| Football | `footballZombie` | Armored, high HP |
| Dancer | `dancingZombie` | Spawns backup dancers |
| Dolphin Rider | `DolphinRiderZombie` | Lane-skipping |
| Flying | `flyingZombie` | Airborne |

---

## Project Structure

```
pvz-sfml/
│
├── source.cpp                          # Entry point
├── MainGame.h / MainGame.cpp
├── mainmenu.h / mainmenu.cpp
├── Levels.h / level.cpp
├── Nextlevels.cpp
├── Plant.h / Plant.cpp
├── PlantFactory.h / PlantFactory.cpp
├── zombie.h / Zombie.cpp
├── ZombieFacory.h / Zombiefactory.cpp
├── bullet.h / bullet.cpp
├── sun.h / sun.cpp
├── Card.h / Card.cpp
├── button.h / button.cpp
├── car.h / car.cpp
├── 23i-0515_23i-0062_updated_uml_class_diagram.pdf
├── README.md
│
├── assets/
│   └── banner.svg
│
├── Images/                             # Game sprites
│   └── [grid, icon, plants, zombies, cards, UI]
│
└── new images/                         # Background textures
    ├── backgroundpng.png
    ├── fire.png
    ├── mainPage.jpg
    ├── night.png
    └── title.png
```

---

## Build & Run

**Developed in Visual Studio 2022 on Windows.** This is the recommended way to build and run the project.

### Prerequisites

- **Visual Studio 2022** (any edition)
- **SFML 2.x for Windows** — download from [sfml-dev.org](https://www.sfml-dev.org/download.php)

### Setup in Visual Studio

```
1. Open the .sln file (or create a new Empty C++ Project and add all .cpp files)
2. Project Properties → C/C++ → Additional Include Directories
   → add: path\to\SFML\include
3. Project Properties → Linker → Additional Library Directories
   → add: path\to\SFML\lib
4. Project Properties → Linker → Input → Additional Dependencies
   → add: sfml-graphics.lib; sfml-audio.lib; sfml-window.lib; sfml-system.lib
5. Copy the SFML .dll files into the project output directory (same folder as the .exe)
6. Ctrl+Shift+B to build, F5 to run
```

> **Image paths** — `source.cpp` has hardcoded absolute paths (`C:\Users\...`). Update these to match your local folder structure before building, or use relative paths like `Images\\night.png`.

---

## Controls

| Input | Action |
|-------|--------|
| `Left Click` — card | Select plant |
| `Left Click` — grid | Place plant |
| `Left Click` — sun | Collect sun |
| `Right Click` | Deselect |
| `Esc` | Menu / pause |

---

## Team

<div align="center">

| | Name | Roll No. |
|--|------|----------|
| `>` | **Ruhan Kamran** | 23i-0062 |
| `>` | **Abubakar** | 23i-0515 |

**CS2001 — Object Oriented Programming · 2024 · FAST NUCES Islamabad**

</div>

---

<div align="center">
<sub>github.com/ruhank-dev</sub>
</div>
