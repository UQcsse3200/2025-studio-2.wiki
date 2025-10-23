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
<img width="1545" height="819" alt="image" src="https://github.com/user-attachments/assets/dd2b75f1-be58-42ec-9aff-01fd5beed6fa" />

