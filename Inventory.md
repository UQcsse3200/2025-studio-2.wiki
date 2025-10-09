## Overview

`InventoryComponent` tracks a player’s items in a **multiset** (stacked counts per `itemId`) split into three bags:
- **`INVENTORY`**: Regular items like keys and usable potions.
- **`UPGRADES`**: Non-consumable items that grant permanent abilities, like a jetpack or glider.
- **`OBJECTIVES`**: Quest-related items that track progress.

It supports adding, checking, counting, and consuming items, and is designed to be a lightweight dependency for systems like Keys/Doors and Collectables with effects for each bag.

### Implementation

`InventoryComponent` contains three internal `Map<String, Integer>`s, one for each bag. The public API uses the `InventoryComponent.Bag` enum to specify which bag to operate on. An **itemId** is a `String` identifier that follows the `thing:descriptor` convention (e.g., `key:pink`, `potion:health`), and the **count** is a non-negative integer representing how many of that item are held. If an item is absent from the map, its count is treated as `0`.  

- **Config-driven behavior:** Item data is loaded via `CollectableService` (`CollectablesConfig`), which may specify:
  - `autoConsume`: apply effect on pickup (item does **not** enter inventory),  
  - `effectId` + `effectParams`: looked up in `ItemEffectRegistry` and applied to the player.

### Public API

**Add**
```java
void addItem(Bag bag, String itemId);
void addItems(Bag bag, String itemId, int amount); // throws IllegalArgumentException if amount < 0
```

**Query**
```java
Map<String, Integer> getInventory();                 // Read-only view
Map<String, Integer> getUpgrades();                  // Read-only view
Map<String, Integer> getObjectives();                // Read-only view

Map<String, Integer> getInventoryCopy();             // Copy getter
Map<String, Integer> getUpgradesCopy();              // Copy getter

void setInventory(Map<String, Integer> inventory);   // Setter
void setUpgrades(Map<String, Integer> upgrades);     // Setter

boolean hasItem(Bag bag, String itemId); // true iff item present in the bag
int getItemCount(Bag bag, String itemId);// 0 if absent
int getTotalCount(Bag bag);              // Total items in one bag
int getGrandTotalCount();                // Total items across all bags
boolean existsAnywhere(String itemId);   // Checks all bags
```

**Use or Remove**
```java
void removeItem(Bag bag, String itemId);          // Remove all of this itemId from a the bag
void resetBag(Bag bag);                           // Clears one bag completely
boolean useItem(Bag bag, String itemId);          // Consumes one from a bag, applies effects
int useItems(Bag bag, String itemId, int amount); // Consume up to 'amount' if available
```

> **Note:** `useItem` and `useItems` primarily apply to the `INVENTORY` bag, as only these items typically have effects upon usage.

**Deprecated Methods**
Older methods that do not specify a bag (e.g., `addItem(String itemId)`) are deprecated and now default to using `INVENTORY` bag.

### Expected Behaviour

1. Items can be **added** to any of the three bags, where they will be stacked.
2. `hasItem(bag, id)` and `getItemCount(bag, id)` correctly query the specified bag.
3. `useItem(Bag.INVENTORY, id)` consumes one instance from the inventory and applies its configured effects.
4. `removeItem(bag, id)` deletes an entire stack from the specified bag only.
5. If an item added to the `INVENTORY` bag has `autoConsume: true`, its effect is applied immediately instead of the item getting stored in the bag.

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
InventoryComponent inventory = player.getComponent(InventoryComponent.class);

// Key flow
inventory.addItem(Bag.INVENTORY, "key:pink");                  // count: pink=1
boolean hasKey = inventory.hasItem(Bag.INVENTORY, "key:pink"); // true
inventory.useItem(Bag.INVENTORY, "key:pink");                  // count: pink=0

// Add items
inventory.addItems(Bag.UPGRADES, "jetpack", 1);
inventory.addItems(Bag.OBJECTIVES, "find-door", 1);

// Query specific bags
int jetpackCount = inventory.getItemCount(Bag.UPGRADES, "jetpack"); // 1

// Use an item from the inventory
inventory.useItem(Bag.INVENTORY, "potion:health"); // Applies heal effect and count decrements
```

## Extensibility

* **Capacity rules**: Add max stack sizes or overall capacity limits if required.
* **Persistence**: Add (de)serialization helpers to save/load the map for checkpoints.
* **Typing**: Replace `String itemId` with a typed ID/enum or registry to avoid typos.

## Class UML Diagram (OLDER)

<img width="800" alt="Inventory UML" src="https://github.com/user-attachments/assets/ebab97cc-11c6-44f4-a27a-e6342d01a8ce" />

## Related Pages

* [Collectables](Collectables)
* [Keys](Keys)
* [Doors](Doors)