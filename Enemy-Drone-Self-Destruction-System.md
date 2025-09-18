The enemy Self-Destruction System enables certain drones to pursue targets and explode on proximity, dealing damage and triggering visual effects. It integrates AI, Physics, animation, and combat components to create dynamic and reactive enemy behavior. The system is modular, allowing different drone types to use self-destruction alongside other AI behaviours such as patrolling and chasing.

## Components
### Destruction drone Component 
* adds self-destruction behaviour to a drone.
* checks target proximity every frame(`update()` method)
* triggers `explode()` when the drone is near the target.
* Explosion Behaviour: Applies damage using `CombatStatsComponent`—Player's bomb_effect` animation. Triggers `destroy` event for cleanup. Removes the component after 0.5 seconds.
* uses a boolean `exploded` flag to prevent multiple explosions

### combatStatsComponent
* Handles health and attack interaction, by `SelfDestructComponent` to apply damage to the target.

### AnimationRenderComponent
* Controls the drone animation.
* plays `bomb_effect` on explosion.
* Scales and manages drone animation such as `float` and `angry float`

## Enemyfactory integration
Creates a drone that pursues a target and explodes when near.
*Components added: CombatStatsComponent, AnimationRenderComponent, DroneAnimationController, SelfDestructComponent (if a target is specified)
* AI Tasks: ChaseTask activated immediately to follow the target.
* Physics: Dynamic body type ensured, Max speed set to 1.8f.
* Animations: float, angry_float, bomb_effect.

### Base Enemy Creation
`createBaseEnemy()` provides core components for all drones:
* Physics, movement, collider, hitbox, touch attack, AI task holder, death on trap, disposal.
* Sets gravity scale to 0 for flying behavior.
* Applies scaled collider and movement speed (1.8f).

## System Behavior
* Activation: When spawned, drones either start idle or pursue a target. Self-destruction drones immediately activate chase behavior if a target is present.
* Proximity Detection: SelfDestructComponent constantly checks the distance to the target.Explodes if within a threshold.
* Explosion Sequence: Damage applied to the target. Animation triggered (`bomb_effect`). Component removal scheduled after 0.5 seconds.
* AI Integration: Tasks are priority-based: chase > self-destruction.Compatible with other behaviors like patrolling or bombing.

## Events
* `destroy`: Signals the game to clean up the drone after explosion.
* `enemyActivated`: Can trigger chase or other tasks.

## Animations
* `float`: Idle hover.
* `angry_float`: Aggressive state.
* `bomb_effect`Explosion animation triggered on self-destruction.
