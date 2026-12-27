# YUUMI

A 2D Godot prototype that takes Flappy Bird and adds combat hazards. The player keeps Yuumi on-screen while dodging projectiles, stuns and instant-death spells, leveling up and collecting gold the longer she survives.
 
![Godot](https://img.shields.io/badge/Godot-4.6-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-355570?logo=godotengine&logoColor=white)

> This is a student project built for CMSC 197 - GDD. <br> It is an unofficial fan game.

## 🎮 Controls
| Action | Key |
|---|---|
| Start / Flap | `Space` |
| Restart after game over | `F` |
 
## 📸 Screenshots
![Main Menu](screenshots/intro.jpg)
![Gameplay](screenshots/gameplay.jpg)
![Game Over](screenshots/game_over.jpg)

## 🎯 Features
- Flap-based movement with health and slow regeneration.
- Randomized projectiles with damage and stun effects.
- Instant-death spells that play a warning first.
- Leveling up to level 18, with more max HP per level.
- Gold earned over time, with a best score for the session.
- Music and sound effects.
 
## 🛠 Running the Project
1. Install Godot 4.6.
2. Clone the repository:
   `git clone https://github.com/freshlybakedsnep/Yuumi.git`
3. Import `project.godot` in Godot.
4. Press `F5` or `Run`.

## 📂 Project Structure
```text
assets/        Sprites, audio, fonts and background
obstacles/     Projectiles, spells and spawners
scenes/        Main, bird, ground and UI scenes
scripts/       Main loop, bird, ground and UI logic
screenshots/   README images
```

## 🐞 Known Issues
- UI may block projectiles visually.

## 👨‍💻 Contributors
- [`@freshlybakedsnep`](https://github.com/freshlybakedsnep) (formerly `G4l3S`): obstacles and spawners, leveling, stun handling, game state UI, some assets
- [`@CL4-Bisk`](https://github.com/CL4-Bisk): ground collisions, project restructuring, documentation, desktop export

---
### 📄 Asset and License Notice
> This is a non-commercial student project. It includes third-party characters, visuals and audio that belong to their respective owners. Do not assume the assets are free to reuse. No open-source license file is included.
