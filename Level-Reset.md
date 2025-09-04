# Overview

## Reset conditions

Currently, the level should only be reset under two conditions:

1. The user has manually reset the level via keyboard input
2. Player is dead (health == 0)

## Reset process

Whenever a new level is created, there are three main steps to it

1. Create Physics engine
2. Load assets
3. Spawn entities

Similarly, when the level is deleted:

1. Dispose of all entities
2. Unload all assets

When we reset the level, we want to create a new level instance without loading and unloading all of the assets the way we do on level creation/deletion, as these are unnecessary and rather costly operations. We also transfer some data between the level instances (such as which direction the player was moving in). This is done via the following:

1. Extract transfer data via getter methods
2. Dispose of all old entities
3. Create new entities
4. Set transfer data via setter methods

Example: `ForestGameArea.java`

```
protected void reset() {
    // Retain all data we want to be transferred across the reset (e.g. player movement direction)
    Vector2 walkDirection = player.getComponent(KeyboardPlayerInputComponent.class).getWalkDirection();

    // Delete all entities within the room
    // Note: Using super's dispose() instead of local as super does not unload assets.
    super.dispose();
    loadLevel();

    // transfer all of the retained data
    player.getComponent(KeyboardPlayerInputComponent.class).setWalkDirection(walkDirection);
}
```

As the data transferred between methods may vary from level to level, reset methods are specific to the game area they're in rather than being declared in `GameArea`.