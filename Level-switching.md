# Overview
## Trigger conditions

As game areas are controlled through `MainGameScreen.java`, a method `switchArea` is used within, taking a `String key` parameter, being the name of the new area we're trying to enter, as well as `Entity player`, the player entity from the previous game area.

This method is currently only triggered when the `"doorEntered"` and `"cutsceneFinished"` events are triggered through the [EventHandler](https://github.com/UQcsse3200/2025-studio-2/wiki/Event-System).

Which area is supposed to follow after the current one is determined through the use of the enum `Areas` as well as the method `getNextArea()`

## Switch process
Whenever `switchArea()` is called, the following processes occur:

1. The old area is disposed of.
**This must be done prior to the creation of the new area**, as otherwise assets tied to `AnimationRenderComponent` may be unloaded, causing entities using these assets to appear as black boxes.

2. The new `GameArea` is generated through the use of the `getGameArea()` method.

3. Local field `gameArea` and `gameAreaEnum` are updated to correspond to the new levels

4. One of the `GameArea`'s `create` methods is used

5. A new event is created via the use of `getNextArea()`, associated with the next area the player is supposed to enter after this newly created one

As null checks are now performed within `getNextArea()` and `getGameArea()` methods, no null checks are necessary within `switchArea()` itself.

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
    M->>N: Assign new area according to getGameArea().
    M->>M: Set current gameArea to newArea
    M->>N: run .createWithPlayer(oldPlayer)
    N->>N: run .spawnPlayer(oldPlayer)
    N->>OP: Get old components
    OP->>N: Return copy of old components
    N->>N: Create the rest of the level
    M->>M: Create new event using getNextArea() to link the new area to the area after
```