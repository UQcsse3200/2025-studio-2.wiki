# Overview
Bomber drones introduce light-based detection and aerial bombing. Unlike drones activated by security cameras, bombers carry their own downward-facing cone light used to scan the environment for the player. When the player enters the cone, the bomber switches from idle flight to an "alert" state  where it moves to hover above the target and release bombs. Idle flying resumes when the player exits the cone light detection range. Colour feedback (blue to red) on the cone light provides a visual cue for the transition between idle and attack states.

Related: [[Projectiles & Explosions | Projectiles & Explosions]]

## Implementation

The base bomber is created with: 
```
EnemyFactory.createBomberDrone(Entity target, Vector2 spawnPos, String bomberId);
```
The patrolling version extends this with:
```
EnemyFactory.createPatrollingBomberDrone(Entity target, Vector2[] route, String bomberId);
```

Internally, the patrolling variant builds the normal bomber first, then adds a patrol route and a low priority patrol task. 


<img width="833" height="293" alt="Screenshot 2025-10-09 at 4 52 31 am" src="https://github.com/user-attachments/assets/e92ff55c-9f6b-47e0-9bb5-1fa0545c9fbb" />


Both bomber variants extend the base drone composition with additional light and bombing components:
* `BombTrackerComponent` tracks active explosives for cleanup and synchronisation.
* `ConeLightComponent` defines the physical cone of light. The colour depends on target detection.
* `ConeDetectorComponent` controls detection logic by emitting `targetDetected` and `targetLost` events.
* `DroneAnimationController` controls transitions between new bomber-specific animations.

The patrolling bomber adds:
* `PatrolRouteComponent` to store the list of waypoints
* `BombPatrolTask` which is a low-priority looped patrol behaviour that hands over to bomb drop tasks when triggered.

**AI Task and Priorities**

Bomber drones coordinate multiple tasks with clear priority ordering:
* BombDropTask (priority 15) executes when the bomber is positioned directly above the player within height tolerance.
    * Triggers the "drop" animation and spawns bombs via the projectile factories.
    * Handles internal cooldown (typically 2s between drops).
* BombChaseTask (priority 10) controls horizontal movement, keeping the drone at an optimal altitude (around 3 units above the player).
* CooldownTask (priority 5) runs teleport/reset behaviour ("teleBomber" animation) when the target is lost.

(Patrolling bomber only) BombPatrolTask (priority 1) controls roaming route when no target is detected.

Priorities mean that drop overrides chase; chase overrides patrol/cooldown.

Related:  [[Bomber AI & Bombing System | Bomber AI & Bombing System]]

## Activation and Events

Unlike camera-activated drones, bombers self-manage detection through the cone system. The event flow is internal.

When target enters cone:
- ConeDetectorComponent emits "targetDetected"
- light turns red
- BombChaseTask.activate()
- BombDropTask runs when aligned

When target leaves cone:
- emits "targetLost"
- light turns blue
- BombChaseTask.deactivate()
- CooldownTask.activate("telebomber")


## Expected Behaviour

Behaviour Loop: Patrol -> Activation -> Chase -> Cooldown -> Teleport -> Resume Patrol

Chase pre-empts cooldown if the enemy is activated before the task finishes.

## Design

Drone animations reflect the current AI behaviour.

| Patrol/Idle | Chase | Bomb Drop | Teleport |
| --- | ---- | ---- | ----|
| ![idel](https://github.com/user-attachments/assets/5d0fe86d-3961-4982-bde7-c076c82101b6) | ![chase](https://github.com/user-attachments/assets/e95e092e-aeb0-493f-acc0-6c51cb25e8fb) | ![drop_bomb](https://github.com/user-attachments/assets/bfc459bd-4136-49cc-a240-0998b28c7d78) | ![teleport](https://github.com/user-attachments/assets/108b7bd4-2f7e-43b3-a28f-7c3df1e7119f)|


## Example Usage
```
// In game area
Vector2 p(int x, int y) { return terrain.tileToWorldPosition(new GridPoint2(x, y)); }

// Stationary bomber
Entity bomber = EnemyFactory.createBomberDrone(player, p(5, 12), "b1");
spawnEntityAt(bomber, new GridPoint2(5, 12), true, true);

// Patrolling bomber
Vector2[] route = { p(2, 10), p(8, 10) };
Entity patrolBomber = EnemyFactory.createPatrollingBomberDrone(player, route, "b2");
spawnEntityAt(patrolBomber, new GridPoint2(2, 10), true, true);
```

### Sequence Diagram: Patrolling Bomber Drone Assembly and Creation
<img width="1335" height="1355" alt="BomberSequence" src="https://github.com/user-attachments/assets/84565686-fef2-4505-8706-863f24ae0ea2" />

