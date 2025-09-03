## Overview

A **door** is a locked component that blocks player progression until it is opened with the correct **key**. Doors are paired with keys via a shared `target` string: the player must hold a matching key in their [`Inventory`](Inventory) to unlock the door on collision. See [`Keys`](Keys) for details on key collection, and [`Collectables`](Collectables) for the general pickup framework.

### Implementation

**Structure**

* `DoorComponent`: core logic handling open/close states.
* `ColliderComponent`: defines the door’s physical boundary in the world.
* `TextureRenderComponent`: renders the closed and open door sprite.
* `ObjectContactListener`: detects player interactions with the door collider and triggers validation.

**Entity Composition**

```java
entity.addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
      .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE))
      .addComponent(new TextureRenderComponent("images/door_closed.png"))
      .addComponent(new DoorComponent(target));
```

### Expected Behaviour

1. A door is spawned into the world with a `target` string (e.g. `"pink-key"`).
2. The door blocks passage via its collider while locked.
3. When the player collides with the door, `DoorComponent` calls `tryUnlock` to check for a matching key. If found, the key is consumed, the door collider is disabled, and the texture swaps to an "open" sprite.  

### Design

Doors are represented as **32×32 pixel sprites**, using dark colours to align with the overall game aesthetic.  
The current assets may be refined animations, or effects in future.

### Extensibility  

- **Visuals**: Change `TextureRenderComponent` for different door styles.  
- **Key Binding**: Set the `target` string in `DoorComponent` to pair with a key.  
- **Unlock Rules**: Override `tryUnlock` for single-use, reusable, or multi-key doors.  
- **Effects**: Add animations, sounds, particles, or texture swaps on unlock.  
- **Events**: Extend listeners (add `door:unlocked` / `door:attempt` / `door:failed`) to trigger more case specific responses.
- **Advanced**: Extend `DoorComponent` for timed, puzzle, or conditional doors.  

### Example Usage

Doors are paired to keys via the `target` string, which follows the `thing:descriptor` format.

**Spawn Door**

```java
Entity door = ObstacleFactory.createDoor("pink-key");
spawnEntityAt(door, new GridPoint2(3,10), true, true);
```

**Trigger Collision Manually**

```java
Entity door =  ObstacleFactory.createDoor("pink-key");
Entity player = PlayerFactory.createPlayer();
door.getEvents().trigger("onCollisionStart", player);
```

### Class UML Diagram

<img width="800" alt="DoorComponentUML" src="https://github.com/user-attachments/assets/b91291b9-5f52-4cbf-b25c-3dfe678b4826" />

### Related Pages

* [Keys](Keys)
* [Collectables](Collectable)
* [Inventory](Inventory)
