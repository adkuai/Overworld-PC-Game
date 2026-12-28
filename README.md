<div align="center">

# 🗺️ Overworld PC Game

**A retro-styled 2D side-scrolling platformer built with Python & Pygame, complete with an animated overworld map, Tiled CSV levels, particle effects, and full sound design.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-4B8BBE?style=for-the-badge&logo=python&logoColor=white)
![Display](https://img.shields.io/badge/Resolution-1200%C3%97704%20%40%2060%20FPS-2E7D32?style=for-the-badge)
![Tiled](https://img.shields.io/badge/Levels-Tiled%20CSV%20%2F%20TMX-6A1B9A?style=for-the-badge)

</div>

---

## ✨ Features

- **Interactive Overworld Map** — Navigate a 6-node overworld with animated stage markers, locked/unlocked node tinting, connecting path lines, decorative clouds & palms, and a floating hat player icon.
- **Responsive 2D Platforming** — Smooth side-scrolling camera, gravity and jump physics, separate horizontal/vertical collision resolution with crates and palm platforms, and dust particles for running, jumping, and landing.
- **Enemies & Combat** — Patrolling animated enemies constrained between invisible boundary tiles with randomized speeds (`3–5 px/frame`). Stomp them from above to trigger an explosion effect and bounce upward, or take damage on contact.
- **Coins & Progression** — Collect animated **Gold coins (`+5`)** and **Silver coins (`+1`)** tracked across the HUD, reach the goal hat to unlock the next node, and manage your `100` HP health bar with `500 ms` post-hit invincibility flashing.
- **Atmospheric Visuals** — Layered sky horizon, drifting clouds, swaying foreground/background palms, animated water along the bottom edge, and pixel-art arcade typography (`ARCADEPI.ttf`).
- **Music & Sound Effects** — Distinct looping soundtracks for the overworld and gameplay levels, paired with dedicated SFX for jumping, collecting coins, stomping enemies, and taking damage.
- **5-Stage Incremental Source** — Preserves every build milestone from a minimal platformer prototype all the way to the finished game in `5 - fixes/`.

---

## 🎮 Controls

### Overworld Map

| Key | Action |
| :---: | :--- |
| `→` (Right Arrow) | Move to the next unlocked level node |
| `←` (Left Arrow) | Move to the previous level node |
| `Space` | Enter the selected level |

### In-Level Gameplay

| Key | Action |
| :---: | :--- |
| `→` / `←` | Run right / left |
| `Space` | Jump (when grounded) |
| Close Window | Quit the game |

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.x**
- **Pygame**

### Installation & Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/adkuai/Overworld-PC-Game.git
   cd Overworld-PC-Game
   ```

2. **Install Pygame**

   ```bash
   pip install pygame
   ```

3. **Launch the final version (`5 - fixes`)**

   ```bash
   cd "5 - fixes/code"
   python main.py
   ```

> **Important:** Run `python main.py` from **inside `5 - fixes/code`**. The game loads graphics, level CSVs, and audio using relative paths (`../graphics/...`, `../levels/...`, `../audio/...`), so running it from the repository root will fail to locate those assets.

---

## 🧱 Project Progression

The repository is organized into five incremental milestones, culminating in **`5 - fixes`** (the playable final release):

| Folder | Milestone | Highlights |
| :--- | :--- | :--- |
| `1 - Basic platformer/` | Core Prototype | Basic movement, jumping, gravity, tile collisions, and dust particles (7 modules) |
| `2 - Level/` | Full Level Engine | Added Tiled CSV/TMX level loading, terrain/grass/palms/crates, coins, enemies, and sky/water/cloud decorations |
| `3 - Overworld/` | Overworld Prototype | Introduced the interactive node map, path drawing, and level-selection icon |
| `4 - gui/` | Unified Game & HUD | Combined overworld + levels with `ui.py` health bar, coin counter, arcade font, and levels `0–2` |
| **`5 - fixes/`** | **Final Playable Game** | **Added looping music & SFX, refined collisions, audio integration, and gameplay fixes** |

<details>
<summary><b>📂 Inspect the final build structure (<code>5 - fixes/</code>)</b></summary>

```text
5 - fixes/
├── audio/
│   ├── level_music.wav
│   ├── overworld_music.wav
│   └── effects/
│       ├── coin.wav
│       ├── hit.wav
│       ├── jump.wav
│       └── stomp.wav
├── code/
│   ├── decoration.py      # Sky, animated water, and drifting clouds
│   ├── enemy.py           # Patrolling animated enemies
│   ├── game_data.py       # Level CSV mappings, overworld positions & unlocks
│   ├── level.py           # Level loader, collisions, scrolling, win/loss checks
│   ├── main.py            # Entry point, Game state machine & main 60 FPS loop
│   ├── overworld.py       # Node map, path rendering & icon movement
│   ├── particles.py       # Jump, landing & enemy explosion particle effects
│   ├── player.py          # Player physics, animations, damage & invincibility
│   ├── settings.py        # Grid size (64 px), screen dimensions (1200×704)
│   ├── support.py         # CSV layout & sprite-sheet/folder importers
│   ├── tiles.py           # Tile, StaticTile, Crate, AnimatedTile, Coin & Palm
│   └── ui.py              # Health bar and coin counter HUD
├── graphics/
│   ├── character/         # idle, run, jump, fall, hat, dust_particles
│   ├── coins/             # gold & silver coin animations
│   ├── decoration/        # clouds, grass, sky, water
│   ├── enemy/             # run & explosion animations
│   ├── overworld/         # animated level nodes 0–5, clouds, palms, hat icon
│   ├── terrain/           # terrain tileset, crate, palm_bg/small/large
│   └── ui/                # health_bar.png, coin.png, ARCADEPI.ttf
└── levels/
    ├── 0/                 # Level 0 CSV layers (terrain, coins, enemies, etc.)
    ├── 1/                 # Level 1 CSV layers
    ├── 2/                 # Level 2 CSV layers
    ├── level_data/        # level_0.tmx source map
    └── tilesets/          # Tiled .tsx tileset definitions
```

</details>

---

## ⚙️ Gameplay & Technical Specs

| Parameter | Value |
| :--- | :--- |
| **Window Size** | `1200 × 704` (`11` vertical tiles × `64 px`) |
| **Frame Rate** | `60 FPS` |
| **Player Stats** | Speed `8`, Gravity `0.8`, Jump Velocity `-16` |
| **Health System** | `100` max HP, `-10` HP per enemy hit, `500 ms` invincibility frames |
| **Coins** | Gold = `5`, Silver = `1` |
| **Enemy Stomp Bounce** | Vertical bounce velocity `-15` with explosion particles |
| **Fall Out / Game Over** | Falling below the screen returns to the overworld; reaching `0` HP resets HP, coins, and unlocked progress to node `0` |

### Level Layers

Each level is composed from **9 CSV layers** exported from Tiled:

`terrain` · `grass` · `crates` · `coins` · `fg palms` · `bg palms` · `enemies` · `constraints` · `player`

> **Note:** Nodes `0–2` each use their own unique CSV level layout (`levels/0/`, `levels/1/`, `levels/2/`), while nodes `3–5` currently reuse the `level_2` layout. In `5 - fixes/code/main.py`, `self.max_level` starts at `2`, so the first three nodes are immediately playable on launch.

---

## 🎧 Audio Breakdown

| Event | File |
| :--- | :--- |
| Overworld BGM | `audio/overworld_music.wav` |
| Level BGM | `audio/level_music.wav` |
| Jump | `audio/effects/jump.wav` (50% volume) |
| Collect Coin | `audio/effects/coin.wav` |
| Stomp Enemy | `audio/effects/stomp.wav` |
| Take Damage | `audio/effects/hit.wav` |

---

## 🛠️ Modifying or Adding Levels

1. Open `5 - fixes/levels/level_data/level_0.tmx` (or create a new map using the tilesets in `5 - fixes/levels/tilesets/`) in [Tiled Map Editor](https://www.mapeditor.org/).
2. Export each of the 9 layers as CSV into a new folder under `5 - fixes/levels/`.
3. Point the corresponding entry in `5 - fixes/code/game_data.py` to your new CSV paths and adjust `'node_pos'` and `'unlock'` as needed.

---

## 🤝 Contributing

Contributions, bug fixes, custom level designs (especially unique maps for nodes `3–5`!), and visual/audio enhancements are welcome.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-level`)
3. Commit your changes (`git commit -m "Add unique layout for level 3"`)
4. Push to the branch and open a Pull Request

---

<div align="center">

**Have fun playing Overworld!** 😊

</div>
