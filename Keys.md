# Overview

A **key** is a specific type of **collectable component** that is picked up by the player and stored in their inventory. Keys are later used to open **locked components** such as doors. See [Collectables](Collectables.md) for the general pickup framework.

## Implementation

**Structure**

* `KeyComponent`: stores the `target` string and defines key-specific logic.
* `CollectableFactory`: creates key entities with the correct components and texture.
* `CollectableComponent` & `ObjectContactListener`: handle pickup flow (see [`Collectables`](Collectables.md)).

**Entity Composition**

```java
entity.addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
      .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE).setSensor(true))
      .addComponent(new TextureRenderComponent("images/key.png"))
      .addComponent(new KeyComponent(target));
```

## Expected Behaviour

1. Key is spawned using `CollectableFactory`.
2. Standard pickup flow occurs (see [`Collectables`](Collectables.md)).
3. On success, `KeyComponent.onCollect` is called and the key (`target`) is added to the player’s inventory. See [`Inventory`](Inventory.md).

## Usage Example

**Spawn Key**

Ensure the subtype exists in the factory before spawning.

```java
Entity key = CollectableFactory.createKey("pink-key"); // "pink-key" is an example of target
spawnEntityAt(button, new GridPoint2(10,15), true,  true); // spawn in scene
```

## Extensibility

* **Visuals**: Swap textures to create different key types.
* **Target Binding**: `target` links a key to its corresponding lock.
* **Custom Behaviour**: Extend `KeyComponent` for different textures, timed expiry, special effects, etc.

## UML