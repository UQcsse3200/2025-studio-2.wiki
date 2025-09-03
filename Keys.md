# Overview

A **key** is a specialised type of **collectable component**. Unlike generic collectables, keys are stored in the player’s inventory and later used to unlock **locked components** such as doors.
See [`Collectables`](Collectables.md) for the general pickup framework.

## Implementation

**Structure**

* `KeyComponent`: stores the `target` string and defines key-specific logic.
* `CollectableFactory`: creates key entities with the correct components and texture.
* `CollectableComponent` & `ObjectContactListener`: handle pickup flow (see [Collectables](Collectables.md)).

**Entity Composition**

```java
entity.addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
      .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE).setSensor(true))
      .addComponent(new TextureRenderComponent("images/key.png"))
      .addComponent(new KeyComponent(target));
```

## Expected Behaviour

1. A key is spawned by `CollectableFactory`.
2. Standard pickup flow occurs (see [Collectables](Collectables.md)).
3. On success, `KeyComponent.onCollect` adds the key (`target`) to the player’s inventory.
4. **Usage**: When interacting with a locked component, the system checks for a matching key (`target`). If found, the lock is opened.

## Usage Example

**Spawn Key**

```java
Entity key = CollectableFactory.createKey("pink-key");
spawnEntityAt(button, new GridPoint2(10,15), true,  true);
```

```java
entity.getEvents().addListener("onCollisionStart");
```


```
    public void beginContact(Contact contact) {
        // First, trigger general collision events (for tooltips, collectables, etc.)
        triggerEventOn(contact.getFixtureA(), "collisionStart", contact.getFixtureB());
        triggerEventOn(contact.getFixtureB(), "collisionStart", contact.getFixtureA());

        Entity a = getEntityFromFixture(contact.getFixtureA());
        Entity b = getEntityFromFixture(contact.getFixtureB());

        if (a == null || b == null) return;

        a.getEvents().trigger("onCollisionStart", b);
        b.getEvents().trigger("onCollisionStart", a);
```

## Extensibility

* **Visuals**: Swap textures to create different key types.
* **Target Binding**: `target` links a key to its corresponding lock.
* **Custom Behaviour**: Extend `KeyComponent` for different textures, timed expiry, special effects, etc.

## UML