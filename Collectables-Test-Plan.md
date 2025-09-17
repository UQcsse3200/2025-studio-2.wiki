## Goal
Verify that `CollectableComponent` correctly handles pickup for config-driven items and that handoff to `InventoryComponent` / effects behaves as intended:
- **Auto-consume** items apply effects on pickup and do **not** enter inventory.
- **Stackable** items enter inventory and apply effects on **use**.
- Pickups are **idempotent per entity** and **ignored** for non-player collisions.
- Config and registry lookups are **safe** (missing config/effect → no crash, no state change).

## Scope
Components under test:
- `CollectableComponent` (pickup contract, idempotency)
- `CollectableService` (config lookup)
- `InventoryComponent` (multiset add/use/remove)
- `ItemEffectRegistry` + handlers (`HealEffect`, `BuffSpeedEffect`)
- Player-side components used by effects (`HealthComponent`, `MovementComponent`)

JUnit assertions are the primary oracle.

## Test Setup / Fixtures
- Load configs once: `CollectableService.load("configs/items.json");`
  - Ensure entries exist for:
    - `potion:health` → `{ autoConsume:true, effectId:"heal", effectParams:{ amount:25 } }`
    - `potion:speed`  → `{ autoConsume:false, effectId:"speedBoost", effectParams:{ multiplier:1.35, durationSec:12 } }`
- Register effects: `ItemEffectRegistry.registerDefaults();`
- Create a player entity with `InventoryComponent`, `HealthComponent`, `MovementComponent`.
- Use `CollectableFactory.createCollectable(id)` to spawn collectable entities.
- Helper: `triggerPickup(collectable, player)` calls `onCollisionStart(player)`.

---

## Primary Paths

### collectableStartsUncollected_andStoresId
**Given** a spawned `potion:speed` collectable  
**Then** player inventory does not contain `potion:speed`  
**And** the collectable’s `getItemId()` returns `"potion:speed"` (ID integrity)

### pickup_AutoConsume_AppliesEffect_DoesNotStack
**Given** `potion:health` (`autoConsume:true`)  
**When** player collides  
**Then** `HealthComponent` increases by configured `amount`  
**And** inventory count for `"potion:health"` remains `0`  
**And** a second collision with the **same entity** does **not** apply again (idempotent)

### pickup_Stacks_WhenNotAutoConsume
**Given** `potion:speed` (`autoConsume:false`)  
**When** player collides  
**Then** inventory count for `"potion:speed"` becomes `1`  
**And** a second collision with the **same entity** does **not** increment (idempotent)

### stacking_AcrossDistinctEntities
**Given** two distinct `potion:speed` entities A and B  
**When** collide with A then B  
**Then** inventory count for `"potion:speed"` becomes `2`  
**And** colliding with A again leaves count at `2` (per-entity guard)

### use_AppliesEffect_AndDecrements
**Given** inventory has `"potion:speed"` count `2`  
**When** `inventory.useItem("potion:speed")`  
**Then** `MovemenbtComponent` has a timed multiplier (1.35) for ~12s  
**And** inventory count becomes `1`  
**And** after duration, multiplier is cleared

## Edge Cases

### nonPlayerCollision_NoOp
**Given** a `potion:health` entity  
**When** a non-player entity (no inventory) collides  
**Then** inventory count and player health remain unchanged

### missingConfig_NoOp
**Given** a collectable with unknown id `"unknown:item"`  
**When** player collides  
**Then** no change to inventory or player stats (safe no-op)

### missingEffectHandler_NoOp
**Given** a config with `autoConsume:true` and `effectId:"unregistered"`  
**When** player collides  
**Then** no crash; no stat change; inventory unchanged

### params_DefaultsAndTypes
**Given** config omits optional fields (e.g., `amount`, `durationSec`)  
**When** effect runs  
**Then** handler uses documented defaults and succeeds  
**And** numeric params provided as ints/floats are coerced via `Number`

### idempotency_IsPerEntity
**Given** one `potion:health` entity and one `potion:speed` entity  
**When** collide twice with the **same** entity  
**Then** only the first collision has effect; second is ignored
