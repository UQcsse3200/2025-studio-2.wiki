
## Overview
Effects are pluggable behaviours applied to the **player** when an item is picked up (auto-consume) or used from inventory. Items reference effects by `effectId` and pass parameters via `effectParams`.

Effects run on:
- **Pickup (`autoConsume: true`):** apply effect immediately; item does **not** enter inventory.
- **Use from inventory:** `inventory.useItem(id)` decrements the stack, then applies the effect.

## Handler contract
```java
public interface ItemEffectHandler {
  /** @return true if applied; false if ignored (e.g., missing component) */
  boolean apply(Entity player, EffectConfig cfg);
}
public record EffectConfig(String itemId, Map<String,Object> params) {}
```

## Registry
```java
public final class ItemEffectRegistry {
  public static void registerDefaults() {
    register("heal", new HealEffect());
    register("speedBoost", new BuffSpeedEffect());
  }
  public static void register(String id, ItemEffectHandler h) { /* put in map */ }
  public static ItemEffectHandler get(String id) { /* lookup */ return null; }
}
```

**Initialization (startup):**
```java
CollectableService.load("configs/items.json");
ItemEffectRegistry.registerDefaults(); // plus any custom registrations
```

## Built-in effects
| effectId     | Params                                          | Behaviour                                        |
|--------------|--------------------------------------------------|--------------------------------------------------|
| `heal`       | `{ "amount": int }`                              | `HealthComponent.heal(amount)`                   |
| `speedBoost` | `{ "multiplier": float, "durationSec": float }`  | Timed speed multiplier on `MovementComponent`    |

## Config examples
```json
{ "id": "potion:health", "autoConsume": true,
  "effectId": "heal", "effectParams": { "amount": 25 } }

{ "id": "potion:speed", "autoConsume": false,
  "effectId": "speedBoost", "effectParams": { "multiplier": 1.35, "durationSec": 12 } }
```

## Adding a new effect
1. **Implement**
```java
public final class FreezeEffect implements ItemEffectHandler {
  @Override public boolean apply(Entity player, EffectConfig cfg) {
    float dur = ((Number) cfg.params().getOrDefault("durationSec", 3)).floatValue();
    var move = player.getComponent(MovementComponent.class);
    if (move == null) return false;
    move.addTimedMultiplier(0f, dur);
    return true;
  }
}
```
2. **Register**
```java
ItemEffectRegistry.register("freeze", new FreezeEffect());
```
3. **Reference in config**
```json
{ "id": "potion:freeze", "autoConsume": false,
  "effectId": "freeze", "effectParams": { "durationSec": 3 } }
```

## UML Diagram

<img width="800" alt="EFFECTS UML" src="https://github.com/user-attachments/assets/2d52e273-804a-48ef-a3ec-c8676b654ce8" />

**Related:** 
- [Collectables](Collectables)
- [Inventory](Inventory)
- [Collectables Config](Collectables-Config)
