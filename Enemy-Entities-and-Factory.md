# Overview
The `EnemyFactory` defines a standard way to create AI-driven enemy NPCs in the game. Each factory method assembles an enemy with the correct configuration, core components and AI tasks.

All enemies share a common baseline with physics, movement, collider, combat and AI Task components. Enemy variants are constructed via different `createX()` methods that add additional components, event listeners and AI tasks dictating in-game behaviour.

## Design
[Design stuff here]

## Base Drone Variant
The simplest enemy variant is a base drone which stays idle at its spawn position until activated by an external trigger (security light) or proximity. Once activated, it chases the target.

```
Entity baseDrone = EnemyFactory.createDrone(target, spawnPos, securityLight);
```
### Core Components and AI Tasks
* `SpawnPositionComponent(spawnPos)`: Store spawn position information for resets
* `ChaseTask`: Pursue the target
* `CooldownTask`: Return to spawn after chase ends
* Inherits all baseline components (physics, collision, combat, rendering, AI container)

### Expected Behaviour
1. Idle: Drone starts at its spawn point with an idle `"float"` animation
2. Activation: When a security light fires `"targetDetected"` the factory-wired listener calls `chaseTask.activate()` / `ChaseTask` proximity-based activation
3. Chase: Drone pursues player until chase conditions fail (distance/line of sight). Fires `"chaseStart"` and `"chaseEnd"` events. 
4. Cooldown: `CooldownTask` activates on `"chaseEnd"`. The drone waits briefly then returns to spawn position. Fires `"cooldownStart"` and `"cooldownEnd"` events.
5. Loop: Drone idles after cooldown until reactivated. Player detection during cooldown pre-empts `ChaseTask` and pursuit is resumed. 

See [[Activation | Enemy Drone Activation System]] for more details.

## Patrolling Drone Variant
The patrolling drone extends the base drone by adding waypoint-based movement. It reuses the same activation, chase and cooldown logic, but inserts a `PatrolTask` so the drone roams a pre-defined path when not chasing.

```
Entity patrolDrone = EnemyFactory.createPatrollingDrone(target, route, securityLight);
```
### Core Components and AI Tasks
* `PatrolRouteComponent(route)`: Stores the ordered set of waypoints that drone traverses
* `PatrolTask(wait=1f)`: Moves between waypoints with short pauses
* `ChaseTask`: Pursues the target when activated
* `CooldownTask`: Returns the drone to last waypoint after chase ends
* Inherits all baseline components (physics, collision, combat, rendering, AI container)

### Expected Behaviour
1. Patrol: Drone follows its waypoint `route` with ping-pong behaviour at ends. Pauses at waypoints.
2. Activation: Same as base drone: security light (`"targetDetected"`) or proximity triggers `ChaseTask`.
3. Chase: Pursues the player until chase conditions fail. Fires `"chaseStart"` and `"chaseEnd"`.
4. Cooldown / Return: `CooldownTask` activated on `"chaseEnd"`. Drone waits briefly then teleports back to last waypoint, resuming patrol.
5. Loop:
    * Patrol -> Activation -> Chase -> Cooldown -> Patrol
    * If player is detected again during cooldown, chase can pre-empt the reset

See [[Activation | Enemy Drone Activation System]] and [[ Patrols | Enemy Patrol System ]] for more details.

## Extensibility
* Add a new enemy type by extending `EnemyConfigs` and implementing a new `EnemyFactory.createX()` method
* Reuse `createBaseEnemy()` to get an enemy entity with core components
* Attach new components and/or AI tasks via the `AITaskComponent`
* Leverage the existing event system