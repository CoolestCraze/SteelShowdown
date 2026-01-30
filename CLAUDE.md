# CLAUDE.md - Project Context

## Project Overview
**CompleteCook (SteelShowdown)** is an open-source GameMaker (GML) platformer engine inspired by Pizza Tower. It's a from-scratch implementation designed to replace decompiled versions with clean, original code.

## Tech Stack
- **Engine:** GameMaker
- **Language:** GML (GameMaker Language)
- **UI Framework:** Gameframe (Haxe-generated)

## Directory Structure
```
scripts/          # 54 script categories - game logic
objects/          # 137 game objects - entities and controllers
rooms/            # 36 levels and scenes
sprites/          # 559+ sprite assets
sounds/           # Music, SFX, Voice audio
shaders/          # Visual effects
fonts/            # Custom fonts
```

## Key Files
- `CompleteCook.yyp` - Main GameMaker project file
- `objects/obj_player/` - Main player character (Create_0, Step_0, Draw_0)
- `objects/obj_levelcontroller/` - Level management and scoring
- `scripts/input_util/` - Input handling system
- `scripts/collision_util/` - Collision detection

## Architecture

### Player State Machine
Player uses enum-based states with dedicated scripts:
- `player_normal` - Default ground state
- `player_mach2`, `player_mach3` - Speed states
- `player_jump`, `player_fall` - Air states
- `player_grab`, `player_punch`, `player_parry` - Combat states
- `player_groundpound`, `player_swingding` - Special moves

### Input System
- Custom `Input` class wrapping keyboard/controller input
- Keybinds stored in `global.keybinds`
- Input buffering for responsive controls

### Script Categories
- `player_*` - Player state implementations
- `enemy_scripts`, `boss_scripts` - AI logic
- `collision_util`, `input_util` - Core utilities
- `sound_util`, `text_util` - Helper functions
- `gameframe` - UI framework integration

## Common Patterns
- State transitions in `obj_player/Step_0.gml`
- Collision checks via `collision_util` functions
- Audio managed through `sound_util` and loop sound system
- Afterimage effects via `afterimage_util`

## Levels
- `entrance_1` through `entrance_10` - Main levels
- `entrance_secret1-3` - Secret levels
- `test_*` - Development/testing rooms
- `mainmenu`, `loading`, `rank` - UI scenes
