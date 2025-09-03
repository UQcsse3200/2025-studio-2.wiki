# Overview
The `EnemyFactory` defines a standard way to create AI-driven enemy NPCs in the game. Each factory method assembles an enemy with the correct configuration, core components and AI tasks.

All enemies share a common baseline with physics, movement, collider, hitbox, touch attack and AI Task components. Enemy variants are constructed via different `createX()` methods that add additional components, event listeners and AI tasks dictating in-game behaviour.

## Design
[Design stuff here]

## Base Drone Variant
The simplest enemy variant is a base drone that can be instantiated with `createDrone(target, spawnPos, securityLight)`. Base drones stay idle at their spawn position until activated by an external trigger (security light) or proximity. Once activated, it chases the target.

### Core Components and AI Tasks
* `SpawnPositionComponent(spawnPos)`: Store spawn position information for resets
* `ChaseTask`: Pursue the target
* `CooldownTask`: Return to spawn after chase ends

### Expected Behaviour
1. Spawn/Idle 
* Drone starts at its spawn point with an idle `"float"` animation
2. Activation
* When a security light fires `"targetDetected"` the factory-wired listener calls `chaseTask.activate()`
* `ChaseTask` also activates if the target enters its chase range
3. Chase
* Drone pursues the player until chase conditions fail (distance/line of sight)
* Fires `"chaseStart"`on activation and `"chaseEnd"` when pursuit ends
4. Cooldown / Reset
* On `"chaseEnd"`, `CooldownTask` activates. The drone waits briefly, then returns to spawn
* Fires `"cooldownStart"` and '"cooldown End"`.
5. Loop
* After cooldown, the drone idles again until reactivated
* If the player is detected during cooldown, `ChaseTask` can pre-empt and resume pursuit

See [[Activation | Enemy Drone Activation System]] for more details.

## Extensibility
* Add a new enemy type by extending `EnemyConfigs` and implementing a new `EnemyFactory.createX()` method
* Reuse `createBaseEnemy()` to get an enemy entity with core components
* Attach new components and/or AI tasks via the `AITaskComponent`
* Leverage the existing event system