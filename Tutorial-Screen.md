# Tutorial Screen

The tutorial screen provides an interactive menu where players can learn game controls, mechanics, and practice in a safe environment before starting the main game.

## Overview

The tutorial screen is a dedicated menu accessible from the main menu, featuring:

- **Category navigation** - Sidebar with sections for Basics, Items, and Mechanics
- **Animated demonstrations** - Player sprites showing movement, jump, and attack animations
- **Practice mode** - Launch button to test controls in a simplified tutorial game area

## Features

| Feature | Description | Behavior |
|---------|-------------|----------|
| **Section Navigation** | Sidebar buttons for different tutorial topics | Active section highlighted in green, updates content dynamically |
| **Animated Sprites** | Looping player animations from texture atlas | Shows walking left/right, jump, and crouch movements |
| **Dynamic Keybinds** | Reads current player keybind configuration | Displays actual keys (e.g., "A", "D") in red text |
| **Practice Button** | Launches tutorial practice area | Creates new MainGameScreen with "tutorial" area ID |
| **Content Sections** | Three main categories: Basics, Items, Mechanics | Items and Mechanics are placeholders for future content |
| **Back Navigation** | Return to main menu button | Properly disposes resources and switches screens |

## Tutorial Sections

### The Basics
Displays fundamental player controls with animated demonstrations:
- **Movement Controls** - Animated left/right walking sprites with dynamic keybind labels
- **Jump Controls** - Jump animation with keybind display
- **Practice Information** - Explains the tutorial area and practice mode
- **Practice Button** - Launches the TutorialGameArea for hands-on practice

### Items (Placeholder)
Future section for item descriptions and functionality.

### Mechanics (Placeholder)
Future section for advanced gameplay mechanics like enemies, interactables and objectives.

## Practice Mode Integration

The practice button launches a simplified tutorial area by leveraging `MainGameScreen`'s optional constructor:

```java
private void launchPracticeLevel(String areaId) {
  logger.info("Launching practice level: {}", areaId);
  game.setScreen(new MainGameScreen(game, areaId));
}
```

**Normal Game:** `new MainGameScreen(game)` → starts at LevelOneGameArea  
**Practice Mode:** `new MainGameScreen(game, "tutorial")` → starts at TutorialGameArea

The tutorial area provides full game features in a safe environment without affecting main game progress.

## Implementation Details

**Key Dependencies:**
- Scene2D UI for menu rendering
- TextureAtlas (`PLAYER.atlas`) for animated sprites
- MainGameScreen for practice mode integration

**Integration:** Accessed from main menu via "Tutorial" button. Practice mode seamlessly transitions to MainGameScreen with tutorial-specific area.

## Assets Required

- `images/superintelligence_menu_background.png` - Background texture
- `images/PLAYER.atlas` - Player animation atlas with LEFT, RIGHT, JUMP, CROUCH regions
- Default game skin for UI elements (buttons, labels, tables)

## Navigation Flow

```
Main Menu → [Tutorial Button] → Tutorial Screen
                                      ↓
                    ┌─────────────────┼─────────────────┐
                    ↓                 ↓                 ↓
                 Basics            Items            Mechanics
                    ↓              (Future)          (Future)
            [Practice Button]
                    ↓
              Main Game Screen
             (Tutorial Area)
```

## See Also

- [Game Screens](Game-Screens.md) - Game Screen handling
- [UI](UI.md) - UI system overview
- [Tutorials](Tutorials.md) - In game pop-ups