## Overview

A **key** is a specific type of `CollectableComponent` that is picked up by the player and stored in the players' [`Inventory`](Inventory). See [`Collectables`](Collectables) for the general pickup framework. Keys are later used to open **locked components** such as [`Doors`](Doors). 

### Implementation

**Structure**

* `KeyComponent`: stores the `target` string and defines key-specific logic.
* `CollectableFactory`: creates key entities with the correct components and texture.
* `CollectableComponent` & `ObjectContactListener`: handle pickup flow (see [`Collectables`](Collectables)).

**Entity Composition**

```java
entity.addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
      .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE).setSensor(true))
      .addComponent(new TextureRenderComponent("images/key.png"))
      .addComponent(new KeyComponent(target));
```

### Expected Behaviour

1. Key is spawned using `CollectableFactory`.
2. Standard pickup flow occurs (see [`Collectables`](Collectables)).
3. On success, `KeyComponent.onCollect` is called and the key (`target`) is added to the player’s inventory.

### Design

Keys are currently represented as a 32×32 pixel sprite. The visual design uses dark, subdued greys to match the overall project aesthetic. 

<img width="32" alt="key sprite" src="https://github.com/user-attachments/assets/19c832e0-7b09-4b62-a5b6-da8e86ce8732" />

At this stage, the sprite is a rough placeholder: it conveys form and scale, but is expected to be iterated on for detail, polish, and consistency with future collectables.

### Naming Convention  

Keys should follow the `thing:descriptor` format for their `target` string.  
For example:  

- `key:pink` — unlocks the pink door  
- `key:gold` — unlocks the gold door  

This ensures consistency with the inventory system and avoids conflicts when binding keys to doors.

### Usage Example

**Spawn Key**

Ensure the subtype exists in the factory before spawning.

```java
Entity key = CollectableFactory.createKey("key:pink"); // "key:pink" is an example of target
spawnEntityAt(button, new GridPoint2(10,15), true,  true); // spawn in scene
```

**Trigger Pickup**

To trigger pickup manually, the following applies:
```java
CollectableComponent key = CollectableFactory.createKey("key:gold"); // create the component
Entity player = PlayerFactory.createPlayer();
key.getEvents().trigger("onCollisionStart", player);
```

### Extensibility

* **Visuals**: Override current `onCollisionStart` and apply visual changes (e.g. texture changes).
* **Target Binding**: `target` links a key to its corresponding lock. See [`Inventory`](Inventory) for clarification on usage.
* **Custom Behaviour**: Extend `KeyComponent` for different textures, timed expiry, special effects, etc.

### UML