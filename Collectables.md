## Overview  

A **collectable** is an abstract base class that defines a standard pickup contract. Specific behaviours and collectable items are implemented by task-specific subclasses (e.g., `KeyComponent`).  

Collisions with collectables are detected and parsed by `ObjectContactListener`, which passes the event to `CollectableComponent`. This component validates the collider, ensures it is the player, prevents duplicate pickups, and determines whether the collection is successful.  

On success, the collectable is removed or hidden and emits an event. **Handling of this event is defined by the specific implementation**. For example, a key may update the inventory, while a heart may increment player health.   

### Implementation  

**Structure**  
- `Collectable`: abstract base defining the pickup contract.  
- Subclasses: implement task-specific behaviour (e.g., `KeyCollectable`, `CoinCollectable`, `HeartCollectable`).  
- `CollectableComponent`: owns runtime pickup logic and guards.  

**Core Components**  
- `CollectableComponent`: validates the collider, prevents duplicate pickups, applies pickup success, and emits events.  
- `CollectableFactory`: creates collectable entities with the correct components and assets.  
- `ObjectContactListener`: detects player collisions and forwards them to `CollectableComponent`.  

## Expected Behaviour  

1. The player enters a collectable’s collider.  
2. `ObjectContactListener` identifies the collectable and calls `onCollisionStart`.  
3. `CollectableComponent.onCollisionStart` validates that the collider belongs to the `PLAYER` layer and that it has not already been collected.  
4. If successful, the collectable disables or hides itself and emits a pickup event. By default, the component is idempotent and cannot be collected twice.  
5. The subclass or listening system responds to the event. For example, a key updates the inventory.  

## Extensibility  

- **Idempotency**: By default, collectables cannot be collected more than once. This safeguard prevents duplicate events and unintended state changes. It can be disabled with `setEnabled(true)` in `CollectableComponent`, but this should only be done for special cases (e.g., repeatable tokens).  

- **Pickup Responses**: The default behaviour of `CollectableComponent` disables the sprite and collider when collected. This can be varied to instead swap textures, trigger animations, play particle effects, or update visuals in another way.  

- **Custom Variables**: Subclasses can introduce additional data fields (e.g., value, duration, sfx). These should be exposed through factory methods so collectables can be created consistently without manual setup.

- **Events**: Ensure subclasses or listening systems determine how this event is handled via implementation of the abstract `CollectableComponent` `onCollect` method in subclass (e.g., inventory update, health increment).  

- **Future Extensions**: New collectable types can be added by creating a subclass of `Collectable` and implementing their specific behaviour in a new component that implements `CollectableComponent`. This will allow the components to reuse the common pickup flow.

## Example Usage  

Collectables should follow the `thing:descriptor` format for their `target` string. 
Ensure the subtype exists in the factory before spawning. For example, creating a key:  

```java
CollectableComponent key = CollectableFactory.createKey("key:gold");
spawnEntityAt(key, new GridPoint2(25, 15), true, true);
```

To trigger pickup manually, the following applies:
```java
CollectableComponent key = CollectableFactory.createKey("key:silver"); // create the component
Entity player = PlayerFactory.createPlayer();
key.getEvents().trigger("onCollisionStart", player);
```

## Class UML Diagram

<img width="800" alt="CollectableComponentsUML" src="https://github.com/user-attachments/assets/b39c93f1-554e-4b42-9e05-35157d5ccdba" />


### Existing Implementations
* [`Keys`](Keys)
