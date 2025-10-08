# Overview
Enemy entities are AI-driven NPCs created in the `EnemyFactory`. The factory standardises how all enemies are built, starting from a shared base entity and layering on variant-specific components, animations and AI tasks that define their behaviour.

### Assembly ###
The `createBaseEnemy()` method provides the core components used by all enemy variants. These include physics, collision, hit box, movement and an empty `AITaskComponent`. It also sets up default properties like zero gravity scale and collider scaling.

Subsequent `create` methods handle the addition of variant-specific components, animations and AI tasks, as well as wiring event listeners for activation.

The baseline components of all enemies are listed in Table 1:

| Component |
| -------- |
| `PhysicsComponent` |
| `PhysicsMovementComponent` |
| `ColliderComponent` |
| `HitboxComponent (NPC)` |
| `TouchAttackComponent (player)`|
| `AITaskComponent`|
| `DeathOnTrapComponent` |

_Default settings:_ Physics body gravity = 0, maxSpeed = 1.4f, collider = (1 x 1)

## Enemy Variants

### 1. Baseline Drone

The simplest enemy variant is a base drone which stays idle at its spawn position until activated by an external security camera. Once activated, it chases the target.

```
Entity baseDrone = EnemyFactory.createDrone(target, spawnPos);
```
Adds:
* `SpawnPositionComponent(spawnPos)`
* `AnimationRenderComponent (drone.atlas)`
* `DroneAnimationController`
* `CombatStatsComponent`

AI Tasks:
* `ChaseTask` for pursuit behaviour
* `CooldownTask` for delay before reset
* Tasks activated on `enemyActivated` event.

Behaviour Loop: Idle -> Chase -> Cooldown -> Idle

## 2. Patrolling Drone
The patrolling drone extends the base drone by adding waypoint-based movement. It reuses the same activation, chase and cooldown logic, but inserts a `PatrolTask` so the drone roams a pre-defined path when not chasing.

```
Entity patrolDrone = EnemyFactory.createPatrollingDrone(target, route, securityLight);
```
Extends `createDrone` with:
* `PatrolRouteComponent(route)`
* `PatrolTask`

Behaviour Loop: Patrol <-> Chase <-> Cooldown <-> Patrol

## 3. Bomber Drone (Cone Light)
The bomber drone variant hovers above targets, detects player via an attached cone light, and drops explosives.

Adds:
* `BombTrackerComponent`
* `ConeLightComponent` - downward facing light
* `ConeDetectorComponent`
* `AnimationRenderComponent (drone.atlas)
* `DroneAnimationController`

AI Tasks:
* BombDropTask(target, 15, 2f, 3f, 0.5f) – drop bombs when aligned
* BombChaseTask(target, 10, 8f, 3f, 0.5f) – maintain hover offset
* CooldownTask(3f, "teleBomber") – reset phase

(Priorities: Drop > Chase > Cooldown)

Events:
* targetDetected → set red light, activate chase
* targetLost → revert blue light, activate cooldown

Behaviour Loop: Idle -> Detection -> Chase/Bomb Drop -> Cooldown (teleport) → Idle

## 4. Patrolling Bomber Drone
This variant patrols a route and drops bombs when detection triggers.
Adds:
* `PatrolRouteComponent(route)`
* `BombPatrolTask`

It inherits the full Bomber setup (light, detection, tasks).

Behaviour Loop: Patrol -> Detection -> Chase/Bomb Drop -> Cooldown (teleport) -> Patrol

## 5. Auto-Bomber Drone
Automatically drops bombs while patrolling, with no activation control.
Adds:
* `SpawnPositionComponent(route[0])
* `PatrolRouteComponent`

## Design

**Idle:**

![idle](https://github.com/user-attachments/assets/3f704bcb-68ca-436d-9c42-57eb4028b8f0) 

**Chase:**



**Scan:**

![scan](https://github.com/user-attachments/assets/5a75b5eb-bcff-419c-a68d-40ccb5d60286)

**Patrol:**

![chase_scan](https://github.com/user-attachments/assets/39cd4cc5-76e6-4221-8c94-0566f426922d)

**Death:**

![death](https://github.com/user-attachments/assets/1db1af57-70ac-4900-99c3-732a86967fd0)




## Bomber Drone Variant
The bomber drone is an attack-focused enemy that diverges from the base drone by using bombing AI tasks and custom animations. Instead of a simple chase, it hovers above the player and drops explosives before resetting.

```
Entity bomberDrone = EnemyFactory.createBomberDrone(target, spawnPos, securityLight);
```

### Core Components and Tasks
* `SpawnPositionComponent(spawnPos)`: Store spawn position information for resets
* `BombChaseTask`: Moves the drone into a hover offset above target
* `BombDropTask`: Releases bomb above player
* `CooldownTask`: Return to spawn after chase ends
* `AnimationRenderComponent`: Has additional `"drop"` animation
* Inherits all baseline components (physics, collision, combat, rendering, AI container)

### Expected Behaviour
1. Idle: Drone idles at spawn with `"float"` animation until activated
2. Activation: Same as other variants: `"targetDetected"` from security light/proximity activates `"BombChaseTask"`
3. Bomb Chase: Drone hovers into position above the player with `"angry_float"` animation
4. Bomb Drop: When in range, `BombDropTask` triggers the `"drop"` animation and spawns explosives
5. Cooldown/Reset: Activates on `"chaseEnd"`. Drone waits, then teleports back to spawn.
6. Loop:
    * Idle -> Bomb Chase -> Bomb Drop -> Cooldown -> Idle
    * Chase can pre-empt cooldown if target is detected again during reset

### Bomber Design

**Idle:**

![idel](https://github.com/user-attachments/assets/5d0fe86d-3961-4982-bde7-c076c82101b6)

**Chase:**

![chase](https://github.com/user-attachments/assets/e95e092e-aeb0-493f-acc0-6c51cb25e8fb)

**Drop Bomb:**

![drop_bomb](https://github.com/user-attachments/assets/bfc459bd-4136-49cc-a240-0998b28c7d78)

**Bomb:**

![bomb](https://github.com/user-attachments/assets/46a60c47-076a-4a06-9c12-bd8f638a4ef9)

**Bomb effect:**

![bomb_effect](https://github.com/user-attachments/assets/2b95322b-095e-4689-af20-568505724cc2)

**Teleport:**

![teleport](https://github.com/user-attachments/assets/108b7bd4-2f7e-43b3-a28f-7c3df1e7119f)



Explosives are created via `ProjectileFactory` and `ExplosionFactory`. 

See also: [[Activation | Enemy Activation System]], [[ Patrols | Enemy Patrol Behaviour ]], Bombing System (Projectiles + Explosion)

## Self-Destruction Drone variant
The Self-Destruction Drone is a fast, detonating enemy that relentlessly chases its target and explodes on contact or when triggered. it focuses entirely on closing the gap with the player, rather than on ranged attacks.

```
Entity SelfDestructDrone = EnemyFactory.createSelfDestructDrone(target,spawnPos)
```
### Core Components and Tasks
* `SpawnPositionComponent`: Stores spawn position data for respawn.
* `SelfDestructComponent`: Handles tracking the target, explosion triggering, and entity cleanup on detonation.
* `ChaseTask(target,10f,2f)`: AI task that continuously moves the drone towards the target until explosion
* `CombatStatsComponent(config.health, config.baseAttack)`: Stores health and attack values, allowing the drone to take and deal damage before Detonation
* `AnimationRenderComponent`: Provides `float`, `angry-float`, and `bomb_effect` animations for idle, chase, and explosion states.
* `DroneAnimationController` : Switches animation based on current state(idle,chasing,exploding).

### Expected Behaviour
1. Spawn: Drone is created at `spawnPos`(if provided) with `float` animation.
2. Chase Activation: if `target` is not null, `SelfDestructComponent` is attached and `ChaseTask` is added and immediately activated. The drone begins moving toward the target at max speed.
3. Pursuit: Drone keeps moving until it reaches the target or is destroyed. Animation switches to angry_float for aggressive feedback.
4. Detonation: Triggered by proximity, damage, death, or a manual 'explode' event.Plays `bomb_effect` animation before removing the entity and applying area damage.
5. Removal: The Drone is destroyed from the world after detonation.
6. Unlike other drone variants, the SelfDestructDrone does not reset or return to spawn. Once activated, it either explodes or is destroyed.
7. Loop: Spawn -> chase -> Explosion -> Remove. 

## Extensibility
* Add a new enemy type by extending `EnemyConfigs` and implementing a new `EnemyFactory.createX()` method
* Reuse `createBaseEnemy()` to get an enemy entity with core components
* Attach new components and/or AI tasks via the `AITaskComponent`
* Leverage the existing event system

## Example Usages
In Game Areas (e.g. `ForestGameArea.java`):
```
Vector2 p(int x, int y) return terrain.tileToWorldPosition(new GridPoint2(x, y));

// Base drone
Entity drone = EnemyFactory.createDrone(player, p(2, 11), securityLight);
spawnEntityAt(drone, new GridPoint2(2, 11), true, true);

// Patrolling drone
Vector2[] route = {p(4, 11), p(6, 11), p(8, 11)};
Entity patrolDrone = EnemyFactory.createDrone(player, route, securityLight);
spawnEntityAt(patrolDrone, new GridPoint2(4, 11), false, false);

// Bomber drone
Entity bomberDrone = EnemyFactory.createBomberDrone(player, p(3, 11), securityLight);
spawnEntityAt(bomberDrone, new GridPoint(3, 11), true, true);
```

## Boss Enemy (WIP)
The Boss drone is a unique enemy used only in the final chase-style boss level. It functions as a moving left boundary that advances with the camera. Contact with the boss results in immediate player death.
This variant does not use `createBaseEnemy` due to its atypical, camera-anchored behaviour.

### Factory Usage
```
Entity boss = EnemyFactory.createBossEnemy(player, spawnPos);
```
Note: Initial implementation uses placeholder visuals (drone atlas) for rendering in the game area.

### Current Behaviour (in development)
* **Visuals:** Reuses `images/drone.atlas`, scaled up to be clearly distinguished from other drone variants.
* **Physics:** Kinematic body, zero gravity. No movement component since position will be driven by camera-anchoring.
* **Combat:** High health, kill-on-contact to be added.
* **AI:** Empty `AITaskComponent` for future behaviours (e.g. spawns, lasers).

### Planned
* **Camera anchoring:** Boss tracks camera's left edge.
* **Kill-on-contact:** Collision with boss will result in immediate player death (death screen & level restart).
* **Attacks:** Laser shower triggers, ranged laser attack, minion spawns.

See also: Boss Enemy (WIP) for implementation details.
