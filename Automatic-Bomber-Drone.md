# Overview
The Automatic Bomber Drone variant is designed to apply consistent environmental pressure rather than reactive behaviour. Unlike other bomber variants, it has no detection or activation logic. It patrols a predefined route and drops bombs at fixed intervals. This makes it ideal for predictable hazards, timed obstacles or background threats that keep players moving through a level.

Related: [[Bomber Drone Variants | Bomber Drone Variants ]], [[Projectiles & Explosions | Projectiles & Explosions]]

## Implementation

This variant is created with:
```
EnemyFactory.createAutoBomberDrone(Entity target, Vector2[] route, String bomberId)
```
It uses the same base entity framework as other drones (builds up from `createBaseEnemy`) but strips away all event-driven AI. Instead, bomb timing is handled by a self-contained component.

**Entity Composition**

* `SpawnPositionComponent` records the start position (first patrol waypoint)
* `PatrolRouteComponent` defines path through the level
* `BomberTrackerComponent` tracks active bombs for cleanup/lifecycle management
* `AutoBombDropComponent` automatically spawns bombs every two seconds.

It inherits the standard base components (physics, movement, collider, hitbox, touch attack and AI).

**AI Task and Priorities**

A single `BombPatrolTask` moves the drone along its route in a continuous loop.

### Key Component: AutoBombDropComponent
The `AutoBombDropComponent` governs bomb spawning independently of the AI task system. It uses frame-based checks via the global `GameTime` service to ensure consistent intervals between drops.

During each update tick it:
1. Checks whether configured cooldown (2s) has elapsed
2. Calculates a spawn position slightly below drone centre
3. Determines target position
4. Instantiates a bomb through `ProjectileFactory.createBomb()` and registers it with the `EntityService`.
5. If present, notifies `BombTrackerComponent` to record the bomb.

## Expected Behaviour

Behaviour Loop: Patrol -> Drop -> Patrol -> Drop...

It moves along the route, dropping explosives every 2s regardless of player proximity or external events. If destroyed or reset, it resumes patrol automatically upon respawn.

## Design

Drone animations reflect the current AI behaviour.

| Patrol | Idle | Chase | Teleport |
| --- | ---- | ---- | ----|
| ![chase_scan](https://github.com/user-attachments/assets/39cd4cc5-76e6-4221-8c94-0566f426922d) | ![idle](https://github.com/user-attachments/assets/3f704bcb-68ca-436d-9c42-57eb4028b8f0) | (Insert) | (Insert) |

## Example Usage
```
Vector2 p(int x, int y) { return terrain.tileToWorldPosition(new GridPoint2(x, y)); }

Vector2[] route = { p(2, 12), p(6, 12), p(6, 14), p(2, 14) };
Entity autoBomber = EnemyFactory.createAutoBomberDrone(player, route, "auto1");
spawnEntityAt(autoBomber, new GridPoint2(2, 12), true, true);

```

### Sequence Diagram: Auto-Bomber Drone Assembly and Creation

<img width="1247" height="1166" alt="AutoBomberSequence" src="https://github.com/user-attachments/assets/7ae94856-3e73-416f-8d01-012bd22f4f28" />
