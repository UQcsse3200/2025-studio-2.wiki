## Overview  

A **collectable** is a concrete component that defines a standard pickup contract. Specific behaviours and collectable items are provided by configuration and handled by listening systems (e.g., inventory/effects handlers), rather than by task-specific subclasses.

Collisions with collectables are detected and parsed by `ObjectContactListener`, which passes the event to `CollectableComponent`. This component validates the collider, ensures it is the player, prevents duplicate pickups, and determines whether the collection is successful.

On success, the collectable is removed or hidden and handed off to the `InventoryComponent`. In a future iteration, this handoff will be replaced by emitting a pickup-request event (e.g., `inventory:pickup:request`). **Handling of this event is defined by the receiving system**—for example, a key may update the inventory, while a heart may increment player health.


### Implementation  

**Structure**  
- `CollectableComponent`: concrete component that implements the pickup contract and guards.  
  Uses an `itemId` (`thing:descriptor`, e.g., `potion:health`, `key:pink`) and **does not** hard-code per-item logic or subclassing.  
- `CollectableFactory`: builds collectable entities (sprite/atlas, sensor collider, `CollectableComponent`) from data.  
- `CollectableService`: loads/serves `CollectablesConfig` for downstream systems (inventory/effects).  
- *(Future)* Event-based handoff will replace direct inventory coupling for pickups.

**Core Components**  
- `CollectableComponent`: validates the collider (player layer), prevents duplicate pickups (idempotent), determines pickup success, and on success **hands off to `InventoryComponent`** (current behaviour) and despawns. In a future iteration, this will **emit a pickup-request event** instead (e.g., `inventory:pickup:request`).  
- `CollectableFactory`: creates collectable entities with the correct visual and collision setup.  
- `ObjectContactListener`: detects player collisions and forwards them to `CollectableComponent` (e.g., `onCollisionStart(player)`).

## Expected Behaviour  

1. The player enters a collectable’s sensor collider.  
2. `ObjectContactListener` identifies the collectable and calls `CollectableComponent.onCollisionStart(player)`.  
3. `CollectableComponent` validates that the collider belongs to the `PLAYER` layer and that it has not already been collected (idempotent).  
4. **On success, the collectable disables or hides itself and hands off to `InventoryComponent`:**  
   - If the item’s config has `autoConsume: true`, the effect is applied immediately (via the effects pipeline) and **inventory count does not change**.  
   - Otherwise, `inventory.addItem(itemId)` is invoked to **stack** the item.  

## Extensibility  

- **Idempotency**: By default, collectables cannot be collected more than once. This safeguard prevents duplicate events and unintended state changes.

- **Pickup Responses**: The default behaviour of `CollectableComponent` disables the sprite and collider when collected. This can be varied to instead swap textures, trigger animations, play particle effects, or update visuals in another way.  

- **Custom Variables**: Subclasses can introduce additional data fields (e.g., value, duration, sfx). These should be exposed through factory methods so collectables can be created consistently without manual setup.

## Example Usage

Collectable IDs follow the `thing:descriptor` format (e.g., `potion:health`, `key:pink`).  
Initialize **configs** first, then **effects**, then spawn and use items.

### 1) Init (once at game start)
```java
// Load all item definitions (JSON → CollectablesConfig[])
CollectableService.load("configs/items.json");

// Register built-in effect handlers (e.g., heal, speedBoost)
// See Effects wiki for details on creating new effects
ItemEffectRegistry.registerDefaults();
```

### 2) Spawn a collectable in the world
```java
Entity potion = CollectableFactory.createCollectable("potion:health");
spawnEntityAt(potion, new GridPoint2(25, 15), true, true);
```

### 3) Runtime pickup via collision (normal flow)
- `ObjectContactListener` forwards the collision to `CollectableComponent.onCollisionStart(player)`.
- If `autoConsume: true` in config → effect applies immediately; item does **not** enter inventory.
- Otherwise → `InventoryComponent.addItem(itemId)` is called to stack it.

### 4) Manual pickup trigger (for tests/tools)
```java
Entity player = PlayerFactory.createPlayer();
potion.getComponent(CollectableComponent.class)
      .getEvents().trigger("onCollisionStart", player);
// Auto-consume items heal/apply immediately; stackable items are added to inventory.
```

### 5) Using a stacked item from inventory
```java
InventoryComponent inventory = player.getComponent(InventoryComponent.class);
inventory.addItems("potion:speed", 2);   // count: speed=2
inventory.useItem("potion:speed");       // makes it so you have the `speed` effect applied for X; count: speed=1
```

## Class UML Diagram

```mermaid
classDiagram
  direction LR

  %% Core runtime
  class CollectableComponent {
    +CollectableComponent(itemId: String)
    +getItemId(): String
    +onCollisionStart(player: Entity): void
    -collected: boolean
  }

  class ObjectContactListener {
    +onCollisionStart(a: Entity, b: Entity): void
  }

  class InventoryComponent {
    +addItem(id: String): void
    +useItem(id: String): void
    +getItemCount(id: String): int
  }

  %% Config & effects
  class CollectableService {
    +load(path: String): void
    +get(id: String): CollectablesConfig
  }

  class CollectablesConfig {
    +id: String
    +autoConsume: boolean
    +effectId: String
    +effectParams: Map<String,Object>
  }

  class ItemEffectRegistry {
    +registerDefaults(): void
    +register(id: String, h: ItemEffectHandler): void
    +get(id: String): ItemEffectHandler
  }

  class ItemEffectHandler {
    <<interface>>
    +apply(player: Entity, cfg: EffectConfig): boolean
  }

  class EffectConfig {
    +itemId: String
    +params: Map<String,Object>
  }

  %% Relationships
  ObjectContactListener ..> CollectableComponent : forwards collisions
  CollectableService o-- "0..*" CollectablesConfig : caches/serves
  CollectableComponent ..> CollectableService : <<use>> lookup(itemId)
  CollectableComponent ..> InventoryComponent : <<use>> addItem(id)
  CollectableComponent ..> ItemEffectRegistry : <<use>> resolve effectId
  ItemEffectRegistry ..> ItemEffectHandler : lookup
```

## Sequence Diagram

```mermaid
sequenceDiagram
  participant Player as Player (Entity)
  participant OCL as ObjectContactListener
  participant Coll as CollectableComponent
  participant Svc as CollectableService
  participant Inv as InventoryComponent
  participant Reg as ItemEffectRegistry
  participant Eff as ItemEffectHandler

  %% 1) Collision detected
  Player->>OCL: enters collectable's sensor collider

  %% 2) Forward to CollectableComponent
  OCL->>Coll: onCollisionStart(player)

  %% 3) Validation / idempotency
  Coll->>Coll: validate PLAYER layer & not already collected

  alt valid pickup
    Coll->>Coll: disable/hide (prepare to despawn)
    Coll->>Svc: get(itemId) → cfg

    alt cfg.autoConsume == true
      %% Apply effect immediately; inventory does NOT change
      Coll->>Reg: get(cfg.effectId)
      Reg-->>Coll: handler (Eff)?
      alt handler found
        Coll->>Eff: apply(player, EffectConfig{ itemId, cfg.effectParams })
        Eff-->>Coll: applied (bool)
        Note right of Coll: inventory count unchanged
      else no handler
        Note right of Coll: safe no-op (warn)
      end
    else stack in inventory
      Coll->>Inv: addItem(itemId)
      Inv-->>Coll: count++
    end

    Coll->>Coll: despawn
  else invalid collider / already collected
    Note right of Coll: ignore (no-op)
  end
```

### Related Documentation
- [Inventory](Inventory)
- [Effects](Effects)
- [Collectables Config]()