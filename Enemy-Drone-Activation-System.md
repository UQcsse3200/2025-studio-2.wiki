# Drone Activation
The enemy activation system determines how AI-controlled enemies transition from idle or patrol behaviour to actively chasing a player based on external triggers, and then return to their original state. Unlike purely proximity-based systems, this system allows event-driven activation via a security light while maintaining distance and line-of-sight (LOS) logic for stopping the chase.

## Key Components


### ChaseTask
`ChaseTask `is a priority-based AI task that moves an entity toward a target when activated. It calculates position relative to the target and handles movement using an internal `MovementTask`.

Activation:
* Triggered externally via an event, e.g., `securityLight.getEvents().addListener("targetDetected", entity -> chaseTask.activate())`
* Can be activated only once the enemy is within a configurable trigger distance to the target.

Deactivation:
* Automatically stops when the target exceeds `maxChaseDistance `or LOS is lost.
* Fires a `"chaseEnd"` event to trigger cooldown task.

Priority:
* Returns negative priority if inactive or if the target is in a “bomb/drop zone” (specific for certain enemy types).
* Returns active priority when chasing conditions are met.

Example Usage:
```
ChaseTask chaseTask = new ChaseTask(target, 10, 5f, 10f);
securityLight.getEvents().addListener("targetDetected", e -> chaseTask.activate());
entity.getComponent(AITaskComponent.class).addTask(chaseTask);

```


## CooldownTask

Design:
`CooldownTask` resets an enemy to its initial state after a chase ends. It is responsible for temporarily stopping movement, waiting for a cooldown duration, and then teleporting the enemy to its patrol start or spawn position instead of beelining back.

Activation:
* Triggered by `"chaseEnd"` events fired from `ChaseTask`.
* Only active tasks have positive priority `(getPriority() = 2)`.

Behaviour:

Stops entity movement and disables gravity -> Waits for the configured waitTime -> Teleports entity to patrol start `(PatrolRouteComponent)` or spawn position `(SpawnPositionComponent)`

Restores physics and triggers `"cooldownEnd"`.

Integration:
* Works seamlessly with patrol, chase, and other AI tasks.

Example Usage:
```
CooldownTask cooldownTask = new CooldownTask(3f);
entity.getEvents().addListener("chaseEnd", cooldownTask::activate);
aiComponent.addTask(cooldownTask);
```
# AI Task Lifecycle
## Design

Idle/Patrol -> Security Light Trigger -> ChaseTask Activated -> Chase Ends (LOS/Distance) -> CooldownTask -> Idle/Patrol

* Enemies do not chase based on proximity- activation requires an event trigger.
* The system maintains previous logic for distance/LOS checks to stop chasing.
* Cooldown ensures the enemy reliably returns to spawn pos instead of backtracking manually.
* Relies on external dependencies, e.g., LightFactory for security light events.

