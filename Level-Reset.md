# Overview

## Reset conditions

Currently, the level should only be reset under two conditions:

1. The user has manually reset the level via keyboard input
2. Player is dead (health == 0)

## Reset process

Much like the GameArea creation process, the reset process is embedded into the parent GameArea class itself, meaning that the reset order is universal across all game areas, even though the abstract methods may be different.

Whenever a new level is created, there are five main steps to it:

1. Create Physics engine
2. Load assets
3. Load prerequisite components (e.g. terrain, UI)
4. Spawn player
5. Save player's default component states (i.e. checkpoint)
6. Spawn all other entities

Notably, spawning the player is separated from spawning other entities, as `spawnPlayer()` method is overloaded to have two separate versions.
Spawning in all other entities is done last as some entities such as enemies may require a player target to have been initialized.

Similarly, when the level is deleted:

1. Dispose of all entities
2. Unload all assets

When we reset the level, we want to create a new level instance without loading and unloading **all** of the assets the way we do on level creation/deletion, as these are unnecessary and rather costly operations. This is done via the following:

1. Dispose of all old entities
2. Load animation assets (Some of these would have been unloaded when the AnimationComponent is disposed of)
3. Load prerequisite components (e.g. terrain, UI)
4. Spawn player **with all of the components it had at the start of the level**
5. Spawn all other entities

`GameArea.java` implementation:

```
protected void reset() {
    // Delete all entities within the room
    // Note: Using GameArea's dispose() instead of the specific area's as this does not unload assets (in theory).
    dispose();

    loadAssets(); // As we also dispose of animation components we have to reload assets
    loadPrerequisites();

    // Components such as health, upgrades and items we want to revert to how they were at
    // the start of the level. Copies are used in order to not lose the original components when
    // the original player is disposed.
    player = spawnPlayer(getComponents());

    loadEntities();
}
```

As some of the data such as entities is different from area to area, the following methods are declared abstract and must be implemented in each new area:
`protected abstract void loadPrerequisites();`
`protected abstract void loadEntities();`
`protected abstract Entity spawnPlayer();`
`protected abstract Entity spawnPlayer(List<Component> componentList);` (Used for level switching)
`protected abstract void loadAssets();`