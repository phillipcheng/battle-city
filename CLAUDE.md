# Battle City - AI Assistant Guide

## Project Overview

Battle City is a Python recreation of the classic 1985 NES tank arcade game. Players control tanks to defend their base (castle) while destroying enemy tanks across 35 levels.

**Original Source:** Forked from [BattleCity Tanks on softpedia.com](http://linux.softpedia.com/get/GAMES-ENTERTAINMENT/Arcade/BattleCity-Tanks-59571.shtml)

## Technology Stack

- **Language:** Python (2/3 compatible)
- **Game Framework:** Pygame
- **Assets:** Sprite sheet (GIF), OGG audio files, custom bitmap font

## Quick Start

```bash
# Install dependencies
pip install pygame

# Run the game
python main.py

# Run in fullscreen mode
python main.py -f
```

## Project Structure

```
battle-city/
├── main.py           # Entry point - initializes globals and starts game
├── game.py           # Main game loop, menu, scoring, level management
├── globals.py        # Shared state container (Globals class)
├── tank.py           # Base Tank class with movement, shooting, collision
├── player.py         # Player tank (extends Tank)
├── enemy.py          # Enemy AI tank (extends Tank)
├── bullet.py         # Bullet physics and collision detection
├── level.py          # Level loading and tile management
├── castle.py         # Player's base/fortress to defend
├── bonus.py          # Power-up items (6 types)
├── explosion.py      # Explosion animation handler
├── timer.py          # Custom timer system for game events
├── label.py          # Floating text labels (score popups)
├── myRect.py         # Extended pygame.Rect with type property
├── joystick.py       # Gamepad/joystick input handling
├── tricks.py         # Cheat/debug mode configuration
├── levels/           # 35 level files (text-based tile maps)
├── images/           # Sprite sheet and screenshots
├── sounds/           # OGG audio files
└── fonts/            # Custom "Press Start" bitmap font
```

## Key Classes and Architecture

### Globals (`globals.py`)
Central state container passed to all game objects. Contains:
- `sprites` - Main sprite sheet surface
- `screen` - Pygame display surface
- `players[]` - Active player tanks
- `enemies[]` - Active enemy tanks
- `bullets[]` - Active bullets
- `bonuses[]` - Active power-ups
- `labels[]` - Floating score labels
- `castle` - Player's base
- `timer` - Global timer instance
- `sounds{}` - Sound effect dictionary
- `tricks` - Debug/cheat mode settings (optional)

### Tank Hierarchy
```
Tank (tank.py)           # Base class: movement, shooting, shields, spawning
├── Player (player.py)   # Player-controlled tank with keyboard controls
└── Enemy (enemy.py)     # AI-controlled with pathfinding, 4 types
```

### Game Flow
1. `main.py` creates `Globals` and `Game` instances
2. `Game.showMenu()` displays intro screen
3. `Game.nextLevel()` loads level and spawns players/enemies
4. Main loop in `Game.nextLevel()` handles input, updates, and rendering
5. `Game.showScores()` displays end-of-level statistics
6. `Game.gameOver()` triggers game over sequence

## Level File Format

Level files are plain text in `levels/` directory (numbered 1-35):

| Character | Tile Type |
|-----------|-----------|
| `.` | Empty space |
| `#` | Brick (destructible) |
| `@` | Steel (indestructible, except with star power-up) |
| `~` | Water (impassable) |
| `%` | Grass (tanks can hide under) |
| `-` | Ice (currently non-functional) |

Grid size: 26x26 characters, each character = 16x16 pixels

## Game Controls

### Player 1 (Keyboard)
- Movement: Arrow keys (Up/Down/Left/Right)
- Fire: Space
- Sound toggle: M
- Quit: Q

### Player 2 (Keyboard)
- Movement: W/A/S/D
- Fire: F

### Joystick Support
- Axis 0/1: Movement
- Button 0 (A): Helmet power-up (cheat)
- Button 1 (B): Fire
- Button 2 (X): Freeze enemies (cheat)
- Button 3 (Y): Fire all directions (cheat)
- Button 4 (Select): Toggle cheat mode

### Cheat Mode Keys (when enabled)
- O: Activate shield
- P: Freeze enemies
- L: Fire in all directions
- , (comma): Toggle cheat mode

## Enemy Types

| Type | Constant | Characteristics |
|------|----------|-----------------|
| Basic | `TYPE_BASIC` | Speed 1, standard |
| Fast | `TYPE_FAST` | Speed 3, quick movement |
| Power | `TYPE_POWER` | Faster bullets (superpowers=1) |
| Armor | `TYPE_ARMOR` | Health 400 (requires 4 hits) |

## Power-Up Types (Bonus)

| Type | Effect |
|------|--------|
| `BONUS_GRENADE` | Destroys all enemies on screen |
| `BONUS_HELMET` | Temporary invincibility (10 sec) |
| `BONUS_SHOVEL` | Upgrades castle walls to steel (10 sec) |
| `BONUS_STAR` | Upgrades tank firepower (stackable 3x) |
| `BONUS_TANK` | Extra life |
| `BONUS_TIMER` | Freezes all enemies (10 sec) |

## Timer System

The `Timer` class manages delayed/repeated callbacks:

```python
# Add a one-time callback after 3 seconds
timer.add(3000, lambda: do_something(), 1)

# Add a repeating callback every 100ms
uuid = timer.add(100, lambda: update_animation())

# Remove a timer
timer.destroy(uuid)
```

## Code Conventions

### Naming
- Classes: PascalCase (`Tank`, `Player`, `Bonus`)
- Methods/variables: snake_case with some camelCase legacy (`toggleFlash`, `enemy_life_image`)
- Constants: UPPER_SNAKE_CASE (`TILE_SIZE`, `STATE_ALIVE`)

### Direction Constants
All movement uses shared constants:
```python
(DIR_UP, DIR_RIGHT, DIR_DOWN, DIR_LEFT) = range(4)
```

### State Management
Entities use state enums for lifecycle:
```python
(STATE_SPAWNING, STATE_DEAD, STATE_ALIVE, STATE_EXPLODING) = range(4)
```

### Coordinate System
- Origin (0,0) is top-left
- Tile size: 16x16 pixels
- Play area: 416x416 pixels (26x26 tiles)
- Sidebar: 64 pixels wide (right side)
- Total window: 480x416 pixels

## Known Issues and Quirks

1. **Ice terrain** - Currently non-functional (acts as empty space)
2. **Tank collision** - Tanks can sometimes get stuck between terrain or each other
3. **Sound system** - Only one sound plays at a time; no audio queuing
4. **Power-up spawning** - Random placement can put bonuses in inaccessible areas (e.g., water)
5. **Timefreeze bug** - Enemies spawned during timefreeze should be paused but aren't
6. **Brick destruction** - Uses simplified block system vs. original's directional destruction

## Development Tips

### Adding a New Level
1. Create file `levels/N` (where N is level number)
2. Use 26x26 grid of tile characters
3. Leave space for castle at bottom center (rows 24-26, columns 12-14)
4. Player spawn positions are hardcoded at tiles (8,24) and (16,24)
5. Enemy spawn positions are hardcoded at tiles (0,0), (12,0), and (24,0)

### Modifying Sprites
- Edit `images/sprites.gif` (96x112 original, scaled 2x to 192x224)
- Sprite coordinates in code use `* 2` multiplier for scaling
- Use `globals.sprites.subsurface(x, y, width, height)` to extract

### Adding New Sounds
1. Place `.ogg` file in `sounds/` directory
2. Load in `Game.__init__()`: `self.globals.sounds["name"] = pygame.mixer.Sound("sounds/name.ogg")`
3. Play with: `self.globals.sounds["name"].play()`

### Testing with Cheats
Enable cheat mode by pressing comma (,) during gameplay. The `Tricks` class in `tricks.py` configures:
- `castle_active` - Castle can't be destroyed
- `freeze_enemy` - Enable freeze power
- `fire_all` - Enable multi-directional fire
- `helmet_me` - Enable on-demand shield
- `max_active_enemies` - Increase enemy count
- `player_bullet_super_power` - Start with max firepower
- `player_lifes` - Extra starting lives
- `player_bullet_speed` - Faster bullets

## File Dependencies

```
main.py
└── game.py
    ├── castle.py
    │   └── explosion.py
    ├── enemy.py
    │   ├── bonus.py
    │   └── tank.py
    │       ├── bullet.py
    │       │   └── explosion.py
    │       ├── explosion.py
    │       └── label.py
    ├── globals.py
    ├── joystick.py
    ├── label.py
    ├── level.py
    │   └── myRect.py
    ├── player.py
    │   └── tank.py
    └── timer.py
```

## High Score System

- Stored in `.hiscore` file (plain text integer)
- Default high score: 20,000
- Valid range: 20,000 - 999,999
- Updated after each stage if beaten
