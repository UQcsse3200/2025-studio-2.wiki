# Overview

A **door** is a locked component that blocks player progression until it is opened with the correct **key**.

Doors are paired with keys via a shared `target` string: the player must hold a matching key in their inventory to unlock the door on collision.

See [`Keys`](Keys.md) for details on key collection, and [`Collectables`](Collectables.md) for the general pickup framework.

## Implementation

**Structure**

* `DoorComponent`: core logic for checking keys and handling the locked/unlocked state.
* `ColliderComponent`: defines the door’s physical boundary in the world.
* `TextureRenderComponent`: renders the closed (and optionally open) door sprite.
* `ObjectContactListener`: detects player interactions with the door collider and triggers validation.

**Entity Composition**

```java
entity.addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
      .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE))
      .addComponent(new TextureRenderComponent("images/door_closed.png"))
      .addComponent(new DoorComponent(target));
```

## Expected Behaviour

1. A door is spawned into the world with a `target` string (e.g. `"gold-door"`).
2. The door blocks passage via its collider while locked.
3. When the player collides with the door:

   * `DoorComponent` checks the player’s inventory for a matching key.
   * If no key is found, the door remains locked.
   * If a key is found, the door unlocks.
4. On unlock, the door:

   * Removes or consumes the key (if single-use).
   * Disables its collider and swaps its texture to an “open” sprite.


## Extensibility

* **Visuals**: Different textures can represent door types (e.g. wooden, iron, sci-fi).
* **Key Binding**: Doors bind to specific keys via the `target` string.
* **Custom Behaviour**: Extend `DoorComponent` to add effects such as animations, fade-outs, or scripted sequences.
* **Reuse Rules**: Configure whether a key is consumed on unlock or retained for multiple doors.
* **Feedback**: Add particle effects, sound, or UI notifications on unlock or failed attempts.
* Emit an unlock event for other systems to react to open door (e.g. play sound, trigger cutscene).

## Related Pages

* [Keys](Keys.md)
* [Collectables](Collectables.md)
* [Inventory](Inventory.md)
