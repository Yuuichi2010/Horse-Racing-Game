# Deadline Runners — 2D Pygame Game

A 2D game built with Python and Pygame. The main game is **Deadline Runners**: race characters with their own skills, spend in-game money in the shop, and keep a history of past races. Two extra minigames are built in: **Egg Collector** and **Space Invader**.

## What's inside

- 60 FPS game loop with fullscreen, resizable, double-buffered rendering
- 13 scenes: Opening, Login, Reward, Settings, Minigame, Deadline Runners, Shop, Accounts, History, Escape, plus the 3 game scenes
- Account system with saved settings (resolution, graphics, sound, character set, track length, items)
- Shop items: Amulet, Endurance, Strength, Swiftness
- Custom `Vector` class for 2D maths and a reusable Scene / Button system
- Space Invader uses pixel-perfect collision (pygame masks)

## Controls

- Arrow keys — move
- Space — shoot / action
- Enter — confirm
- Backspace — go back
- Mouse — click buttons

## How to run

Windows only. Requires Python 3 and Pygame:

```bash
pip install pygame
python Scripts/Game.py
```

Run from the repository root, so the game can find `Scripts/` and `Assets/`.

## Project structure

| File | What it does |
| --- | --- |
| `Scripts/Game.py` | Entry point: game loop, scenes, accounts, assets, sound |
| `Scripts/Scenes.py` | All menu and game scenes |
| `Scripts/DeadlineRunners.py` | The main racing game (characters, skills, events) |
| `Scripts/EggCollector.py` | Egg Collector minigame |
| `Scripts/SpaceInvader.py` | Space Invader minigame |
| `Scripts/Classes.py` | Vector, Surface, Button and other helpers |
| `Scripts/AccountData.txt` | Demo account data (plaintext, demo only) |

## Known limitations

- The `Assets/` folder (fonts, sprites, sounds) is **not included** in this repository snapshot — the game needs it at the repository root to run.
- Audio is set up for one specific Windows device (`CABLE Input (VB-Audio Virtual Cable)`), so sound may fail on other machines.
- Built in 2021 as a first-year university project; kept here as a portfolio piece.























