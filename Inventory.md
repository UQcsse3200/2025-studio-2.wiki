## Overview

`InventoryComponent` tracks a player’s items as a **multiset** (stacked counts per `itemId`).
It supports adding, checking, counting, and consuming items, and is designed to be a lightweight dependency for systems like Keys/Doors and Collectables with effects.

### Implementation

`InventoryComponent` is a map-backed multiset (`Map<String, Integer>`) of `itemId → count`. An **itemId** is a `String` identifier that follows the `thing:descriptor` convention (e.g., `key:pink`, `potion:health`), and the **count** is a non-negative integer representing how many of that item are held. If an item is absent from the map, its count is treated as `0`.  

- **Config-driven behavior:** Item data is loaded via `CollectableService` (`CollectablesConfig`), which may specify:
  - `autoConsume`: apply effect on pickup (item does **not** enter inventory),  
  - `effectId` + `effectParams`: looked up in `ItemEffectRegistry` and applied to the player.

### Public API

**Add**
```java
void addItem(String itemId);
void addItems(String itemId, int amount); // throws IllegalArgumentException if amount < 0
```

**Query**
```java
boolean hasItem(String itemId);          // true iff count > 0
int getItemCount(String itemId);         // 0 if absent
int getTotalItemCount();                 // sum over all stacks
```

**Use or Remove**
```java
void removeItem(String itemId);          // remove all of that itemId
void useItem(String itemId);             // consume 1 if present
void useItems(String itemId, int amount);// consume up to 'amount' if available
```

**Effects integration (internal)**

```java
// Called on pickup when cfg.autoConsume == true, and on use():
// Looks up handler by cfg.effectId and applies with cfg.effectParams.
private void applyEffects(CollectablesConfig cfg);

// See wiki: "Collectables Config" and "Effects" for defining effects and behaviours.
```

### Expected Behaviour

1. Items can be **added** one-by-one or in batches (stacking).
2. `hasItem(id)` returns `true` iff current count > 0.
3. Using items reduces counts (never below 0). `useItems(id, amount)` consumes up to `amount`, and stops if depleted.
4. Removing an item deletes an entire stack by `itemId`.
5. If an item’s config has `autoConsume: true`, pickup applies its effect immediately and does not change inventory counts.


### Example Usage

```java
Entity player = PlayerFactory.createPlayer();

// Key flow
inventory.addItem("key:pink");        // count: pink=1
inventory.useItem("key:pink");        // count: pink=0

// Potion (auto-consume on pickup)
inventory.addItem("potion:health");   // applies effects from config immediately; no stack change

// Potion (with `auto-consume` false)
inventory.addItems("potion:speed", 2); // count: speed=2
inventory.useItem("potion:speed");     // applies effect from config on use; count: speed=1

```

## Extensibility

* **Capacity rules**: Add max stack sizes or overall capacity limits if required.
* **Persistence**: Add (de)serialization helpers to save/load the map for checkpoints.
* **Typing**: Replace `String itemId` with a typed ID/enum or registry to avoid typos.

## Class UML Diagram

<img width="800" alt="Inventory UML" src="https://github.com/user-attachments/assets/ebab97cc-11c6-44f4-a27a-e6342d01a8ce" />

## Related Pages

* [Collectables](Collectables)
* [Keys](Keys)
* [Doors](Doors)