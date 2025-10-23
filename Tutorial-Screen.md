# Tutorial Screen

The tutorial screen provides an interactive menu where players can learn game controls, mechanics, and practice in a safe environment before starting the main game.

## Overview

The tutorial screen is a dedicated menu accessible from the main menu, featuring:

- **6 Category Navigation** - Sidebar with sections for Basics, Items, Upgrades, Level Mechanics, Enemies, and Lore
- **Practice Button** - Located in the sidebar to launch a practice level
- **Animated demonstrations** - Player, enemy, and item sprites showing various animations
- **Dynamic keybinds** - Displays actual configured keys from the player's keymap

## Features

| Feature | Description | Behavior |
|---------|-------------|----------|
| **Section Navigation** | Sidebar buttons for six tutorial topics | Active section highlighted in green, updates content dynamically |
| **Animated Sprites** | Looping animations from texture atlases | Shows movement, attacks, items, and environmental objects |
| **Dynamic Keybinds** | Reads current player keybind configuration | Displays actual keys (e.g., "A", "D") in red text |
| **Content Sections** | Six categories with detailed information | Basics, Items, Upgrades, Level Mechanics, Enemies, and Lore |

## Tutorial Sections

### The Basics

Displays fundamental player controls with animated demonstrations:

- **Movement Controls** - Animated left/right walking sprites with dynamic keybind labels (LEFT/RIGHT animations)
- **Jump Controls** - Jump animation with keybind display (JUMP animation)
- **Crouch Controls** - Crouch animation with keybind (CROUCH animation)

### Items

Displays consumable items with animations:

- **Health Potions** - Red potion with spinning animation, restores health
- **Speed Potions** - Blue potion with spinning animation, temporary speed boost
- **Slow Potions** - Purple potion with spinning animation, slows enemies
- **Key** - Static image, opens locked doors

### Upgrades

Shows permanent upgrade items:

- **Dash Powerup** - Enables dash ability
- **Glide Powerup** - Enables gliding/controlled falling
- **Jetpack Powerup** - Enables jetpack ability

### Level Mechanics

Interactive environmental elements:

- **Buttons** - Activates mechanisms when stepped on
- **Pressure Plates** - Triggers doors or platforms
- **Moving Cubes** - Pushable/moveable objects for puzzles
- **Ladders** - Climbable surfaces
- **Spikes** - Hazards that damage player
- **Minigame Terminals** - Computer terminals with interactive games
- **Doors** - Animated doors that can be opened/closed

### Enemies

Enemy types with animations:

- **Flying Bat** - Aerial enemy with flying animation
- **Drone** - Multiple states: angry_float, drop, and teleport animations
- **Laser Traps** - Animated laser-on state

### Lore

Background story and narrative elements:

- Explains game setting and context
- Provides story motivation for the player

- **Lost Hardware** - Collectable lore items
- **CODEX Entries** - Interactable terminals

**Normal Game:** `new MainGameScreen(game)` → starts at LevelOneGameArea  
**Tutorial Mode:** `new MainGameScreen(game, "tutorial")` → starts at TutorialGameArea

The tutorial area provides full game features in a safe environment without affecting main game progress.

## Implementation Details

**Key Dependencies:**

- Scene2D UI for menu rendering
- Multiple TextureAtlases (PLAYER.atlas, drone.atlas, health-potion.atlas, etc.) for animated sprites
- MainGameScreen for practice mode integration
- Keymap system for dynamic keybind display

## Assets Required

### Textures

- `images/superintelligence_menu_background.png` - Background texture
- `images/key.png` - Key item
- `images/dash_powerup.png` - Dash upgrade
- `images/glide_powerup.png` - Glide upgrade
- `images/jetpack_powerup.png` - Jetpack upgrade
- `images/button.png` - Button mechanic
- `images/cube.png` - Moveable cube
- `images/plate.png` - Pressure plate
- `images/ladder.png` - Ladder
- `images/spikes_sprite.png` - Spike hazard
- `images/terminal_on.png` - Terminal
- `images/lost_hardware.png` - Lore collectable

### Texture Atlases

- `images/PLAYER.atlas` - Player animations (LEFT, RIGHT, JUMP, CROUCH)
- `images/drone.atlas` - Drone enemy animations
- `images/health-potion.atlas` - Health potion
- `images/speed-potion.atlas` - Speed potion
- `images/slow-potion.atlas` - Slow potion
- `images/flying_bat.atlas` - Flying bat enemy
- `images/laser.atlas` - Laser trap
- `images/animated-monitors.atlas` - Terminal
- `images/doors.atlas` - Door

## Navigation Flow

```text
Main Menu → [Tutorial Button] → Tutorial Screen
                                      ↓
        ┌─────────────┬───────────────┼───────────────┬─────────────┬─────────┬────────────────┐
        ↓             ↓               ↓               ↓             ↓         ↓                ↓
     Basics        Items          Upgrades    Level Mechanics   Enemies     Lore      [Practice Button]
                                                                                              ↓
                                                                                    Main Game Screen
                                                                                    (Tutorial Area)
                                                                                              ↓
                                                                                      [Complete Level]
                                                                                              ↓
                                                                                         Main Menu
                                                                                
```

## See Also

- [Game Screens](Game-Screens.md) - Game Screen handling
- [UI](UI.md) - UI system overview
- [Tutorials](Tutorials.md) - In game pop-ups
