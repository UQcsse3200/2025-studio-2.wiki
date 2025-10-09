## Overview

A **door** is a locked component that blocks player progression until it is opened with the correct **key**. Doors are paired with keys via a shared `target` string: the player must hold a matching key in their [`Inventory`](Inventory) to unlock the door on collision. See [`Keys`](Keys) for details on key collection, and [`Collectables`](Collectables) for the general pickup framework.

The `DoorComponent` now supports both static doors (barriers that never transition areas) and transition doors (doors that move the player into another game area when opened). Switch and door logic has been consolidated into the component for easier maintenance.

The `levelId` field indicates the target game area that a door leads to. When the door is open and the player enters, the component triggers a `doorEntered` transition event so the game can handle switching areas.

### Implementation

**Structure**

* `DoorComponent`: core logic handling open/close states and triggers game area change.
* `ColliderComponent`: defines the door’s physical boundary in the world.
* `TextureRenderComponent`: renders the closed and open door sprite.
* `ObjectContactListener`: detects player interactions with the door collider and triggers validation.

**Entity Composition**

```java
entity.addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
      .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE))
      .addComponent(new TextureRenderComponent("images/door_closed.png"))
      .addComponent(new DoorComponent(target, area, level));
```

**Constructor**

```java
DoorComponent(String keyId, String levelId, boolean isStatic, String target)
```

* `keyId`: Identifier of the key required to open this door.
* `levelId`: The identifier of the target game area this door leads to (if applicable)
* `isStatic`: If true, the door acts as a static barrier and never transitions.
* `target`: Optional target identifier (used for linking or in-area transitions).

### Expected Behaviour

1. A door is spawned into the world with a `target` string (e.g. `"pink-key"`).
2. The door blocks passage via its collider while locked.
3. On collision with the player:
 - If Locked: `DoorComponent` calls `tryUnlock` to check for a matching key. If found, the key is consumed, the door collider is disabled, and the texture swaps to an "open" sprite.  
 - If already open: the door triggers an area transition via `area.trigger("doorEntered", levelId, player)`.

### Design

Doors are represented as **pixel sprites**, using dark colours to align with the overall game aesthetic.  
The current assets may be refined animations, or effects in future.

Closed sprite: 

<img width="100" alt="Screenshot 2025-09-04 at 1 42 39 pm" src="https://github.com/user-attachments/assets/58aefcb9-166a-4cbe-a43e-decce34343dd" />

Open sprite: 

<img width="100" alt="Screenshot 2025-09-04 at 1 51 19 pm" src="https://github.com/user-attachments/assets/7acebfc7-6f76-496b-b46e-a702f49091f1" />

### Extensibility  

- **Visuals**: Change `TextureRenderComponent` for different door styles.  
- **Key Binding**: Set the `target` string in `DoorComponent` to pair with a key.  
- **Unlock Rules**: Override `tryUnlock` for single-use, reusable, or multi-key doors.  
- **Effects**: Add animations, sounds, particles, or texture swaps on unlock.  
- **Events**: Extend listeners (add `door:unlocked` / `door:attempt` / `door:failed`) to trigger more case specific responses.
- **Advanced**: Extend `DoorComponent` for timed, puzzle, or conditional doors.  

### Example Usage

Doors are paired to keys via the `target` string, which follows the `thing:descriptor` format. Doors generate the new game area via the `level` string.

**Spawn Door**

```java
Entity door = ObstacleFactory.createDoor("pink-key", area, false,"forest");
spawnEntityAt(door, new GridPoint2(3, 10), true, true);
```

**Trigger Collision Manually**

```java
Entity door = ObstacleFactory.createDoor("pink-key", area, true, "forest");
Entity player = PlayerFactory.createPlayer();
door.getEvents().trigger("onCollisionStart", player);
```

### Class UML Diagram

<img width="800" alt="DoorComponentUML" src="https://github.com/user-attachments/assets/b91291b9-5f52-4cbf-b25c-3dfe678b4826" />

### Related Pages

* [Keys](Keys)
* [Collectables](Collectable)
* [Inventory](Inventory)
