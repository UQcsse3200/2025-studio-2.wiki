# Entity Spawner System  

## Overview  
The **Entity Spawner System** is a data-driven framework for instantiating game entities. Entities are defined in **JSON configuration files** and created dynamically at runtime using the **Spawner** and **SpawnRegistry**.  

This approach reduces hard-coded dependencies, simplifies maintenance, and empowers designers to modify game content without modifying source code.  

## Architecture  

**High-level flow:**  

```
Config JSON → Spawner → SpawnRegistry → Factory → Entity → EntityService
```

1. **Config JSON**: Defines entity attributes and parameters.  
2. **Spawner**: Parses JSON into a standardized argument object (`EntityArgs`).  
3. **SpawnRegistry**: Maps `type` → factory function.  
4. **Factory**: Constructs the appropriate entity with required components.  
5. **EntityService**: Registers the entity into the game world.  
6. **Linking System**: Resolves cross-entity references (`id` and `linked`).  

## Config Files  

Located under `core/assets/level-assets/.../config.json`.  

### Example  

```json
{
  "name": "The Surface",
  "mapSize": [100, 70],
  "playerSpawn": [2, 10],
  "miniMap": "images/minimap_surface.png",

  "entities": [
    {
      "type": "door",
      "id": "door2",
      "levelId": "Level2",
      "x": 20,
      "y": 5
    },
    {
      "type": "collectable",
      "subtype": "potion",
      "target": "health",
      "x": 8,
      "y": 30
    }
  ]
}
```

## Entity Arguments Definition  

To standardize JSON parsing, all entities support the following fields. These act like an **enum/struct definition** for entity configuration.  

| Field       | Type      | Default     | Description                                                                 |
|-------------|-----------|-------------|-----------------------------------------------------------------------------|
| `type`      | String    | **required**| Entity category (e.g., `door`, `collectable`, `platform`, `enemy`).        |
| `subtype`   | String    | `null`      | Entity specialization (`static`, `volatile`, `patrollingDrone`, etc.).     |
| `id`        | String    | `null`      | Unique identifier for linking with other entities.                         |
| `linked`    | String    | `null`      | ID of another entity this one is connected to (e.g., pressure plate → platform). |
| `levelId`   | String    | `null`      | Target game area identifier (used by transition doors).                    |
| `target`    | String    | `null`      | Additional target (e.g., linked door ID, collectable type).                |
| `x` / `y`   | Float     | `0`         | World position.                                                            |
| `sx` / `sy` | Float     | `1.0`       | Scale factor in X/Y dimensions.                                            |
| `dx` / `dy` | Float     | `0`         | Directional offset (used for moving entities).                             |
| `speed`     | Float     | `0`         | Movement speed (for dynamic entities).                                     |
| `range`     | Float     | `0`         | Travel distance for moving platforms, enemies, etc.                        |
| `rotation`  | Float     | `0`         | Starting rotation (degrees).                                               |
| `extra`     | String    | `null`      | Arbitrary metadata for custom logic.                                       |
| `centerX`   | Boolean   | `true`      | Whether to center the entity on the X axis.                                |
| `centerY`   | Boolean   | `true`      | Whether to center the entity on the Y axis.                                |
| `safeX`     | Float     | `0`         | Safe spawn X coordinate (fallback for respawns).                           |
| `safeY`     | Float     | `0`         | Safe spawn Y coordinate (fallback for respawns).                           |

### Java Representation  

```java
public class EntityArgs {
    public String type;
    public String subtype;
    public String id;
    public String linked;
    public String levelId;
    public String target;

    public float x = 0f;
    public float y = 0f;
    public float sx = 1f;
    public float sy = 1f;
    public float dx = 0f;
    public float dy = 0f;
    public float speed = 0f;
    public float range = 0f;
    public float rotation = 0f;

    public String extra;

    public boolean centerX = true;
    public boolean centerY = true;
    public float safeX = 0f;
    public float safeY = 0f;
}
```

## Spawner  

The **Spawner** interprets JSON entries into `EntityArgs`, then queries the `SpawnRegistry` for the correct factory.  

```java
Entity entity = SpawnRegistry.create(args);
ServiceLocator.getEntityService().register(entity);
```

## SpawnRegistry  

Acts as the central **lookup table** for entity creation.  

```java
SpawnRegistry.register("door", a ->
    ObstacleFactory.createDoor(a.keyId, a.levelId, a.isStatic, a.target)
);

SpawnRegistry.register("collectable", a ->
    CollectableFactory.createCollectable(a.subtype, a.target)
);
```

- **Register once** per entity type.  
- Factories remain isolated and reusable.  
- New entities only require a factory + a registry entry.  

## Linking System  

Entities can reference each other through `id` and `linked`.  

**Example:**  

```json
{ "type": "platform", "id": "movingPlatform1", "subtype": "moving", "x": 0, "y": 13, "sx": 2, "sy": 0.5, "speed": 1.5, "range": 8 },
{ "type": "pressurePlate", "x": 5, "y": 13, "linked": "movingPlatform1" }
```

- The Spawner resolves `"linked": "movingPlatform1"` to the correct entity.  
- Enables puzzle mechanics (e.g., pressure plate toggles a moving platform).  

## Diagrams  

**UML**

```mermaid
classDiagram
    direction LR

    class LevelConfig {
      +name: String
      +mapSize: int[2]
      +playerSpawn: int[2]
      +miniMap: String
      +entities: List<E>
    }

    class E {
      +type: EntityType
      +subtype: Subtype
      +id: String
      +linked: String
      +target: String
      +levelId: String
      +tooltip: String
      +extra: String
      +direction: String
      +x: int
      +y: int
      +sx: float
      +sy: float
      +speed: float
      +range: float
      +rotation: float
      +dx: float
      +dy: float
      +safeX: float
      +safeY: float
      +centerX: boolean
      +centerY: boolean
    }

    class EntityType {
      <<enum>>
    }

    class Subtype {
      <<enum>>
    }

    class Spawner {
      +spawnAll(cfg: LevelConfig): void
      -linkEntities(): void
      -addIdentifier(e: Entity, id: String): void
    }

    class SpawnRegistry {
      +register(type: EntityType, factory: EntityFactory): void
      +create(e: E): Entity
      -factories: Map
    }

    class EntityFactory {
      <<interface>>
      +create(e: E): Entity
    }

    class DoorFactory
    class CollectableFactory
    class PlatformFactory
    class EnemyFactory
    class ObstacleFactory

    class Entity
    class EntityService {
      +register(e: Entity): void
      +unregister(e: Entity): void
      -entities: List
    }

    %% relationships
    LevelConfig o-- E
    E --> EntityType
    E --> Subtype

    Spawner --> LevelConfig
    Spawner --> SpawnRegistry
    Spawner --> EntityService
    Spawner --> Entity : spawns

    SpawnRegistry o-- EntityFactory
    DoorFactory ..|> EntityFactory
    CollectableFactory ..|> EntityFactory
    PlatformFactory ..|> EntityFactory
    EnemyFactory ..|> EntityFactory
    ObstacleFactory ..|> EntityFactory

    EntityService --> Entity : registers

```
## Benefits  

- **Data-driven**: Entities defined in JSON, not hardcoded.  
- **Extensible**: New types = add a factory + registry call.  
- **Maintainable**: Centralized spawn + link logic.  
- **Designer-friendly**: Easy to modify levels without code changes.  
