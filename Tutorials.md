# In-Game Tutorials

## Overview
The in-game tutorial system displays guides for player actions. These tutorials appear as entities within the game world and are made of an image (for action) and text (keybind).
New tutorials markers can easily be added for any player action.

## Key Components

| Class | Role | Description |
| :--- | :--- | :--- |
| **`TutorialComponent`** | **Renderer** | Draws the action image and the associated key. |
| **`TutorialFactory`** | **Entity Creator** | A factory that simplifies the creation of pre-configured tutorial entities so that they can be added into the game world easily. |

## How It Works

**Factory**: The `TutorialFactory` is used to create a tutorial `Entity`.
**Keybind**: The factory gets the integer keycode from `Keymap.getActionKeyCode()` and converts it to a human-readable string.
**Initialization**: A `TutorialComponent` is created with the image path and the resolved key text. The entity's scale is set so that the image does not look stretched.
**Rendering**: The `TutorialComponent` extends `TextureRenderComponent`, so it uses its parent's `draw()` method to render the tutorial image as well as the text.

## Usage Guide

> [!NOTE]
> Ensure Assets are Loaded in the game area before adding the entity.

```java
// In your GameArea class (e.g., LevelOneGameArea.java)
public class MyGameArea extends GameArea {
    private static final String[] gameTextures = {
            // ... other textures
            "images/tutorials/jump.png" 
    };
}
```

### Spawning the Tutorial Entity
In `GameArea`'s `loadEntities()` metho, you can use the `TutorialFactory` to create and spawn the tutorial.

```java
// In your GameArea's loadEntities() method
spawnEntityAt(TutorialFactory.createJumpTutorial(), ...);
```
