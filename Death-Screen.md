# Death Screen

The death screen provides a comprehensive game-over overlay that automatically appears when the player dies, offering restart and main menu options with proper input and audio management.

## Overview

The death screen is an overlay system that activates on player death, featuring:

- **Semi-transparent overlay** - Dark background with 70% opacity covering the entire screen
- **Typewriter effect** - Death messages display with animated typing for dramatic effect  
- **Random death prompts** - Variety in messaging through a predefined array of death messages
- **Complete input blocking** - Disables all player controls and pause menu access during display
- **Automatic audio management** - Pauses background music when shown, resumes when dismissed
- **Navigation options** - Clear restart and main menu buttons with hover effects

## Features

| Feature | Description | Behavior |
|---------|-------------|----------|
| **Overlay Display** | Semi-transparent background covering entire screen | 70% opacity dark overlay maintains game world visibility |
| **Typewriter Effect** | Animated text display for death messages | Uses TypingLabel with custom timing for dramatic effect |
| **Input Blocking** | Prevents all player actions during death screen | Disables KeyboardPlayerInputComponent and pause menu |
| **Audio Control** | Pauses/resumes background music automatically | Manages BGM_03_mp3.mp3 playback with error handling |
| **Random Messages** | Variety in death messaging | Selects from predefined array of death prompts |
| **Navigation Options** | Restart and Main Menu buttons | Clean button layout with clear visual styling |

## Automatic Behavior

When the death screen appears:
- Background music pauses automatically
- All player input is blocked (movement, abilities, pause menu)
- Death message displays with typewriter animation
- Only death screen buttons remain interactive

When the death screen is dismissed:
- Background music resumes automatically  
- Player input is fully restored
- UI components are properly cleaned up
- Game returns to normal state

## Implementation Details

**Key Dependencies:**
- Scene2D UI for overlay rendering
- TypingLabel for typewriter effects  
- ServiceLocator for input and audio management
- MainGameScreen for game state integration

**Integration:** The death screen is automatically added to game area UI and triggers on player death events.

## Death Prompts Messages

Death prompts are loaded from `deathscreen-prompts.txt` and stored in a `HashMap` categorized by "death cause" (`TrapComponent`, `DeathZoneComponent`, `BombComponent`, `AutonomousBoxComponent`, `Drone`).
 This allows for **cause based death messages** for the player. Prompts are randomly selected from the matching category's list.

- **Fallback Behavior**: If no specific cause is matched (or with random 10% chance), a default prompt category will be used.

### File Format
The prompts file uses a simple format where lines ending in `:` define categories, and subsequent lines are prompts for that category.
Empty lines or lines starting with `#` are ignored.

Example Syntax
```ruby
# By default, the death cause if default
Death by unknown

TrapComponent:
# These are added to TrapComponent Prompts list
Gettrapped!
Another Death by a stationary object.

# This sets the current category to default
:
Another Default prompt
```

## See Also

- [UI](UI.md) - UI system overview.