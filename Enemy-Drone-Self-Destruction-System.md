The self destruction system enables certain drones to pursue targets and explode on proximity, dealing damage and triggering visual and audio effects. It integrates AI, physics, animation, and combat components to create dynamic and reactive enemy behaviour. 

The `selfDestructComponent` can be attached to any enemy that needs explosive behaviour, working alongside AI tasks like patrolling or chasing.

## Components
**`SelfDestructComponent`**
* Checks target proximity each update tick
* Calls `explode()` when within collision radius or when target moves beyond a maximum range
* On explosion, deals damage through `CombatStatsComponent`, plays `"bomb_effect"` animation and triggers a `"selfExplosion"` event
* Listens for `"bomb_effect"` end to disable the entity cleanly by deactivating its physics body and stopping animations
* Plays `sounds/explosion.mp3` effect
* Uses an internal `exploded` flag to prevent multiple triggers

**`CombatStatsComponent`**
* Provides health and attack for both drone and target (i.e. entity damaged by blast)

**`AnimationRenderComponent`**
* Controls animation state, scaling and timing
* Handles visual transition from idle to aggressive to explosion

See [Self Destruct Drone](Self-Destruct-Drone) for details on factory integration and expected drone behaviour.

## Events
* `selfExplosion`: Signals explosion trigger
* `bomb_effectEnd`: Triggers entity disabled
* `enemyActivated` starts chase and cooldown tasks

## Animations
* `float`: Idle hover.
* `angry_float`: Aggressive state.
* `bomb_effect` explosion animation triggered on self-destruction

### Uml Diagram
<img width="1223" height="790" alt="Screenshot 2025-10-25 123309" src="https://github.com/user-attachments/assets/690ca1a1-7e73-4705-b47b-220f11a5985b" />


