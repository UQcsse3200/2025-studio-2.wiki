# Overview
## Trigger conditions

As game areas are controlled through `MainGameScreen.java`, a method `switchArea` is used within, taking a `String key` parameter, being the name of the new area we're trying to enter, as well as `Entity player`, the player entity from the previous game area.

This method is currently only triggered when the `"doorEntered"` event is triggered through the [EventHandler](https://github.com/UQcsse3200/2025-studio-2/wiki/Event-System).

## Switch process
Whenever `switchArea()` is called, the following processes occur:

1. The old area is disposed of.
**This must be done prior to the creation of the new area**, as otherwise assets tied to `AnimationRenderComponent` may be unloaded, causing entities using these assets to appear as black boxes.

2. A switch case is used to determine what level the player should move to next.
Example:
```
GameArea newArea = null;
String newLevel = "";

switch (levelId) {
  case "cutscene1" -> {
    newArea = new CutsceneArea("cutscene-scripts/cutscene1.txt");
    newLevel = "level2";
  }
  case "level2" -> {
  ...
}
```

3. If the `newArea` created is no longer null (i.e. a valid level to switch to was found within the switch case statement), the area is created using the `createWithPlayer()` method in order to pass some of the original player's components such as the `InventoryComponent`.

Notably, this is only possible as copy constructors are used for the components we want to pass to the new player and `.dispose()` does not fully delete the entity, instead removing its links to every other class in order to be cleared by the garbage collector.

## Sequence diagram:
```mermaid
sequenceDiagram
    autonumber
    participant M as MainGameScreen
    participant O as oldArea
    participant OS as oldAreaEntities
    participant N as newArea
    participant OP as oldPlayer
    M->>O: run .dispose()
    O->>OS: for entity in entities:
    OS->>OS: run entity.dispose()
    M->>N: Assign new area according to switch case.
    M->>N: run .createWithPlayer(oldPlayer)
    N->>N: run .spawnPlayer(oldPlayer)
    N->>OP: Get old components
    OP->>N: Return copy of old components
    N->>N: Create the rest of the level
    M->>M: Set current gameArea to newArea
```