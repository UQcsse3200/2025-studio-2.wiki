# Overview
The Drone is the simplest enemy variant in the game. It serves as a baseline for all other AI-driven enemies, demonstrating the full activation and behaviour cycle without any patrol or light-detection logic. The drone switches from idle to chase behaviour (after security camera activation) and pursues the player until the player breaks line of sight or exceeds the chase range. 

Related:  [[Enemy Activation System | Enemy Activation System]]

## Implementation

Drone creation is handled in `EnemyFactory.createDrone()`. This method builds upon the shared base entity defined in `EnemyFactory.createBaseEnemy()`, which provides the core physics, movement, collider, hitbox, and AI task infrastructure.
```
public static Entity createDrone(Entity target, Vector2 spawnPos) { ... }
```

The Drone adds a small number of additional components on top of the base entity:
* A `SpawnPositionComponent` to record its initial spawn coordinates for resets
* A `CombatStatsComponent` defining its health and attack values from the `enemies.json` config file
* A `DroneAnimationController` to handle animation state transitions.

**AI Task and Priorities**

The Drone's behaviour is driven by two AI tasks registered in `AITaskComponent`:

* A `ChaseTask` configured to pursue the player within a 5-unit range
* A `CooldownTask` which initiates a 3s recovery phase when the chase ends before teleporting back to the spawn position
The drone listens to `enemyActivated` and enables both tasks. 

Related:  [[Chase | Enemy Chase Behaviour]], [[Cooldown | Enemy Cooldown Behaviour]]

## Expected Behaviour

The behaviour loop is defined as: Idle -> Chase -> Cooldown -> Teleport -> Idle

If the player is detected again during cooldown, the chase task immediately pre-empts the cooldown and re-activates.

## Design

Drone animations reflect the current AI behaviour.

| Idle | Chase | Teleport |
| ---- | ---- | ----|
| ![idle](https://github.com/user-attachments/assets/3f704bcb-68ca-436d-9c42-57eb4028b8f0) | (Insert) | (Insert) |

## Example Usage
Spawn drones in game areas with activation component.

```
// In game area
public void spawnDrone() {
    Vector2 p(int x, int y) return terrain.tileToWorldPosition(new GridPoint2(x, y));

    Entity drone = EnemyFactory.createDrone(player, p(2, 11));
    drone.addComponent(new ActivationComponent("securityCamId");

    spawnEntityAt(drone, new GridPoint2(2, 11), true, true);
}
```

## Sequence Diagram: Base Drone Assembly and Creation

<img width="1116" height="942" alt="image" src="https://github.com/user-attachments/assets/ad2916e0-1cb2-4208-96c4-d416eccb7ec8" />
