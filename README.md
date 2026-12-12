# Player Movement Rigid

![Unity](https://img.shields.io/badge/Unity-6000.3.11f1-000000?logo=unity&logoColor=white)
![Render Pipeline](https://img.shields.io/badge/Render%20Pipeline-URP%2017.3.0-blue)
![Genre](https://img.shields.io/badge/Genre-2D%20Action%20Platformer-orange)

A 2D side-scrolling action platformer and endless runner built with **Unity 6 (`6000.3.11f1`)**. The project centers on `Rigidbody2D`-driven character movement, wall jumping, pooled fireball combat, patrolling melee enemies, traps, collectibles, and procedural room generation.

---

## Table of Contents

- [Features](#features)
- [Controls](#controls)
- [Architecture & Scripts](#architecture--scripts)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Tech Stack & Packages](#tech-stack--packages)
- [Asset Credits](#asset-credits)

---

## Features

- **Physics-Based 2D Movement & Wall Jumping**
  - Smooth horizontal movement and directional sprite flipping using `Rigidbody2D`.
  - Ground and wall detection via `Physics2D.BoxCast`.
  - Wall-jump mechanics with cooldown handling and multi-jump support.
- **Fireball Combat**
  - Object-pooled fireball projectiles fired in the player's facing direction.
  - Impact explosion animations and collision-based enemy damage.
- **Procedural Room Generation**
  - `RoomSpawner` dynamically instantiates randomized room prefabs (`room1`, `room2`, `room3`) ahead of the player for continuous progression.
- **Enemies & Hazards**
  - Patrolling melee enemies that switch from patrol routes to melee attacks when the player enters sight range.
  - Environmental traps including arrow traps, fire traps, spikeheads, moving side/saw hazards, and enemy projectiles.
- **Health, Invulnerability & Pickups**
  - Shared health system for the player and enemies with a HUD health bar and health pickups.
  - Temporary invulnerability frames (iFrames) with flashing sprite feedback and layer collision ignoring.
- **UI, Collectibles & Audio**
  - Coin collection and HUD counter, live distance tracker, pause menu, and a Game Over screen showing final distance, coins collected, and scene restart.
  - Persistent singleton `SoundManager` (`DontDestroyOnLoad`) for sound effects.

---

## Controls

| Action | Input |
| :--- | :--- |
| **Move Left / Right** | `A` / `D` or `Left` / `Right` Arrow |
| **Jump / Wall Jump** | `Space` |
| **Fireball Attack** | `Left Mouse Button` |
| **Pause / Resume** | `Esc` |

---

## Architecture & Scripts

All gameplay scripts are organized by domain under `Assets/scripts/`:

| Module | Scripts | Responsibility |
| :--- | :--- | :--- |
| **Player** | `jumping.cs`, `playerAttack.cs`, `projectile.cs` | Movement, ground/wall checks, wall jumping, pooled fireball shooting, and projectile impact |
| **Enemies** | `EnemyPatrol.cs`, `MeeleEnemy.cs` | Waypoint patrolling and sight-based melee attacks |
| **Traps** | `ArrowTraps.cs`, `firetraps.cs`, `spikehead.cs`, `enemy_side.cs`, `EnemyProjectile.cs`, `enemydamage.cs` | Automated traps, projectiles, and contact damage |
| **Health** | `health.cs`, `healthbar.cs`, `healthcollector.cs` | Damage, iFrames, death/Game Over handling, UI bar, and healing items |
| **Rooms** | `RoomSpawner.cs`, `Room.cs`, `door.cs` | Endless room spawning and room/door transitions |
| **Collectables** | `Coin.cs`, `CoinManager.cs`, `CoinUI.cs` | Coin pickup logic, tracking, and HUD display |
| **Core & UI** | `cameracontrol.cs`, `DistanceUI.cs`, `GameOverUI.cs`, `PauseMenu.cs`, `soundmanager.cs` | Camera tracking, distance HUD, pause/game-over menus, and audio playback |

---

## Project Structure

```text
player-movement-rigid/
├── Assets/
│   ├── Animation/              # Animator controllers & clips (player, enemy, fireball, traps)
│   ├── Audio/                  # SFX and background audio clips
│   ├── Dragon Warrior Files/   # Character sprites, effects, and demo assets
│   ├── levels/                 # Game scenes (active build scene: level 1.unity)
│   ├── prefabs/                # Reusable prefabs (player, enemies, rooms, traps, collectables)
│   ├── scripts/                # C# gameplay scripts organized by system
│   ├── Settings/               # Universal Render Pipeline (URP) settings
│   └── sprites/                # Tile, environment, and UI sprites
├── Packages/
│   └── manifest.json           # Unity package dependencies
└── ProjectSettings/            # Unity project & build configuration
```

---

## Getting Started

### Prerequisites

- [Unity Hub](https://unity.com/download)
- **Unity `6000.3.11f1`** (with 2D and Universal Render Pipeline support)

### Setup & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/adaksayan27-creator/player-movement-rigid.git
   ```
2. Open **Unity Hub**, click **Add** (or **Add project from disk**), and select the cloned `player-movement-rigid` folder.
3. Open the project using Unity **`6000.3.11f1`**.
4. In the **Project** window, open the main scene:
   ```text
   Assets/levels/level 1.unity
   ```
5. Press **Play** in the Unity Editor.

---

## Tech Stack & Packages

- **Engine:** Unity `6000.3.11f1`
- **Render Pipeline:** Universal Render Pipeline (`com.unity.render-pipelines.universal` `17.3.0`)
- **Input:** Unity Input System (`com.unity.inputsystem` `1.19.0`) & legacy `Input` axis/key bindings
- **2D Tooling:** `com.unity.2d.animation`, `com.unity.2d.tilemap`, `com.unity.2d.sprite`, `com.unity.2d.spriteshape`
- **UI:** Unity UI & TextMesh Pro (`com.unity.ugui` `2.0.0`)

---

## Asset Credits

- **Dragon Warrior Character & Effect Assets:** [graphictoon.com](https://www.graphictoon.com) (see `Assets/Dragon Warrior Files/Read Me.txt`)
