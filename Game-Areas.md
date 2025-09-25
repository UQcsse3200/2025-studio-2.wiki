# Introduction

Game areas are areas within the game that have their own terrain, entities and UI.
The aim of game areas is to make it easy to create different levels and areas within the same game screen.

The `Forest Game Area` within the `Main Game Screen` is an example of a game area.
<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/98dbafe8e19a2b359bc70694a5fe08bf22ec73e0/assets/wiki/ScreenManagement.png" width="600">
</p>



## Resource Management

Assets can be loaded/unloaded at both the screen and game area levels.

In the example game there is only one game area, however, it is very straight forward to add a new game area. This is an example of what it would look like if we added a new (made-up) game area called `Forest2GameArea`.

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/e4d8a0a4a92da42d1583efae8810bb17e3b75a1c/assets/wiki/game%20areas%20example.PNG" width="800">
</p>

There are going to be some assets that are relevant to all game areas within the screen, e.g. the exit button on the Main Game screen.
These would be loaded in the screen using the `Resource Service`.

Whereas assets that are only needed for a single game area, e.g. the `Game Area Display` which displays the game area's name, can be loaded by the game area using the `Resource Service`.

This is what asset loading and unloading would look like for a screen which started with a `ForestGameArea` then transition to a `Forest2GameArea`.

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/e4d8a0a4a92da42d1583efae8810bb17e3b75a1c/assets/wiki/game%20area%20resources.PNG" width="800">
</p>

## Standardisation

As all game areas will have very similar creation procedures, with the main exception being which entities are spawned in, the following functions are implemented within the `GameArea` class itself instead of having a unique implementation for each of its children:

- `public void create()`
- `public void createWithPlayer(Entity oldPlayer)`
- `public void reset()`

As some of the data such as entities is different from area to area, the following methods are declared abstract and must be implemented in each new area separately:
- `protected abstract void loadPrerequisites();`
- `protected abstract void loadEntities();`
- `protected abstract Entity spawnPlayer();`
- `protected abstract Entity spawnPlayer(List<Component> componentList);` (Used for level switching)
- `protected abstract void loadAssets();`

### Level creation:

The process for creating the level is standardized across all children of `GameArea`:

1. Create Physics engine
2. Load assets
3. Load prerequisite components (e.g. terrain, UI)
4. Spawn player
5. Save player's default component states (i.e. checkpoint)
6. Spawn all other entities

Notably, spawning the player is separated from spawning other entities, as `spawnPlayer()` method is overloaded to have two separate versions.
Spawning in all other entities is done last as some entities such as enemies may require a player target to have been initialized.

# Usage

## Initialising and Moving Between Game Areas

Intialise a game area within the screen: 
``` Java
TerrainFactory terrainFactory = new TerrainFactory(renderer.getCamera());

ForestGameArea forestGameArea = new ForestGameArea(terrainFactory);
forestGameArea.create();
```

Transition to a new game area within the same screen:
``` Java
forestGameArea.dispose();
ForestGameArea2 forestGameArea2 = new ForestGameArea2(terrainFactory);
forestGameArea2.create();
```

## Death Markers
Game areas track player death locations for displaying a marker:
- Use `recordDeathLocation(Vector2 location)` to log death location.
In `reset()` after all other entities are loaded, `spawnDeathMarkers()` is called which iterates through the stored locations and creates a small, non-interactive entity for the player death location.
The markers are automatically drawn on reset.

# UML Diagram:

<img width="840" height="829" alt="image" src="https://github.com/user-attachments/assets/404cc5e9-2fed-47a8-82cd-d59da3f0bee9" />