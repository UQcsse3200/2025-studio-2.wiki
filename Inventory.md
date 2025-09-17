## Overview

`InventoryComponent` tracks a player’s items as a **multiset** (stacked counts per `itemId`).
It supports adding, checking, counting, and consuming items, and is designed to be a lightweight dependency for systems like Keys and Doors.

### Implementation

`InventoryComponent` is a map-backed multiset (`Map<String, Integer>`) of `itemId → count`. An **itemId** is a `String` identifier that follows the `thing:descriptor` convention (e.g., `key:pink`, `potion:health`), and the **count** is a non-negative integer representing how many of that item are held. If an item is absent from the map, its count is treated as `0`.  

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

For consumable items (e.g., potions), InventoryComponent delegates to configured effect logic (via `applyEffects` parsed with item config) when the item is added or used. This allows potions to auto-apply buffs or health changes without explicit system calls.


### Expected Behaviour

1. Items can be **added** one-by-one or in batches (stacking).
2. `hasItem(id)` returns `true` iff current count > 0.
3. Using items reduces counts (never below 0). `useItems(id, amount)` consumes up to `amount`, and stops if depleted.
4. Removing an item deletes an entire stack by `itemId`.


### Example Usage

```java
Entity player = PlayerFactory.createPlayer();

// Add a pink key
inventory.addItem("key:pink");              // count: pink=1

// Use one pink key
inventory.useItem("key:pink");              // count: pink=0

// Add 10 purple keys
inventory.addItems("key:purple", 10);       // count: purple=10

// Remove all pink keys (stack cleared)
inventory.removeItem("key:pink");           // count: pink=0

// Check if purple keys remain
boolean hasPurple = inventory.hasItem("key:purple"); // true

```

## Extensibility

* **Capacity rules**: Add max stack sizes or overall capacity limits if required.
* **Persistence**: Add (de)serialization helpers to save/load the map for checkpoints.
* **Typing**: Replace `String itemId` with a typed ID/enum or registry to avoid typos.

## Class UML Diagram

<img width="800" alt="InventoryComponentUML" src="https://github.com/user-attachments/assets/4761667b-2273-418b-9e6e-e98afbe2ef2f" />

## Related Pages

* [Collectables](Collectables)
* [Keys](Keys)
* [Doors](Doors)
