# Chase System

The chase system provides reusable event-activated chase behaviour for enemy drones. Enemies will pursue the player once they are activated. See [[Activation | Enemy Drone Activation System]] for more details.

# ChaseTask
## Design
`ChaseTask` is an AI task that makes the drone move toward the player once activated. By default, it is not runnable (priority set to -1) and only becomes eligible for scheduling when its `activate()` method is called (typically via the `enemyActivated` event from an `ActivationComponent`.

Chase task uses a `MovementTask` subtask and configurable parameters to control behaviour:
* **maxChaseDistance:** Maximum distance between the entity and its target before chase ends
* **activeGracePeriod:** Minimum guaranteed chase duration (seconds). This prevents chase from ending instantly if the player leaves line of sight immediately after activation.
* **Line of Sight (LOS) check:** Chase only ends if the player has been out of sight for more than 250ms (`LOS_GRACE_MS`)
* **Events:**
    * Fires `chaseStart` when chase begins
    * Fires `chaseEnds` when chase ends (typically transitioning to cooldown)

## Expected Behaviour
* **Activation:**
    * External system calls `activate()`
    * Chase becomes eligible to run
* **While chasing:**
    * Drone moves toward player each update via `MovementTask`
    * Movement speed can be adjusted via `PhysicsMovementComponent`
* **Chase ends when:**
    * Player exceeds `maxChaseDistance`
    * Player is out of line of sight for longer than the grace period 
    * OR the task is explicitly deactivated

### Example Usage
In `createPatrollingDrone()` (`EnemyFactory.java`)
```
AITaskComponent ai = new AITaskComponent()
    .addTask(new PatrolTask(route, 1.5f))
    .addTask(new CooldownTask(3f))
    .addTask(new ChaseTask(target, 10f, 2f)); // Chase for at least 2s, max dst 10 units

enemy.addComponent(ai);

// Enemy activation
enemy.getEvents().addListener("enemyActivated", () -> {
    chaseTask.activate();
    cooldownTask.activate();
});
```

Configure chase speed in `EnemyFactory.java`
```
drone.getComponent(PhysicsMovementComponent.class).setMaxSpeed(1.4f);
```

### Priority
`getPriority()` returns:
* 10 while active and after active grace period ends (without end conditions)
* -1 when inactive or when end conditions are met

This allows handover to `CooldownTask` (priority 5) and `PatrolTask` (priority 1).

### Expected Full Behaviour

* Patrol: Enemy follows waypoints (`PatrolTask`)

* Activation: Security system detects player, sends `enemyActivated` then `chaseTask.activate()`

* Chase: Pursues player until end conditions are met

* Cooldown: After chase ends, enemy idles for a period then teleports to patrol (`CooldownTask`)

* Return to Patrol: Enemy resumes patrol until next activation

### Class Diagram
<img width="840" height="872" alt="chaseTask" src="https://github.com/user-attachments/assets/1a6756fd-1b65-427b-84a9-9607626fe9d2" />
