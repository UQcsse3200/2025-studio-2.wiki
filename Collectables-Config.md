## Overview
Collectable behaviour is **defined in JSON** and loaded at startup.  
Each entry defines a stable `itemId` and optional effect info. Inventory stays simple; effects are applied via handlers.

- Loader: `CollectableService.load("configs/items.json")`
- Consumers: `CollectableComponent` (pickup handoff), `InventoryComponent` (stack/use), `ItemEffectRegistry` (effects)

## File Location & Loading
- **File:** `configs/items.json` (array of item definitions)
- **Load once at game start:**
```java
CollectableService.load("configs/items.json");
ItemEffectRegistry.registerDefaults();
```

## Naming Convention

Use `thing:descriptor` naming schema, e.g., `potion:health`, `potion:speed`, `potion:slow`, `key:door`.

## Fields

```java
public class CollectablesConfig {
    public String id;
    public String name;
    public String sprite;
    public String description;
    public boolean autoConsume;
    public int ttl = 0;
    public List<String> tags;
    public List<EffectConfig> effects;
}
```

### See also

- [Collectables](Collectables)
- [Inventory](Inventory)
- [Collectables Config](Collectables-Config)


