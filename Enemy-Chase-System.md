# Chase System

The chase system provides reusable event-activated chase behaviour for enemy drones. Enemies will pursue the player once their receive an activation event from a security system (see Activation System).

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
```
// e.g. in EnemyFactory.java createPatrollingDrone()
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

```
// Configure chase speed in EnemyFactory.java
drone.getComponent(PhysicsMovementComponent.class).setMaxSpeed(1.4f);
```

### Expected Full Behaviour

* Patrol: Enemy follows waypoints (`PatrolTask`)

* Activation: Security system detects player, sends `enemyActivated` then `chaseTask.activate()`

* Chase: Pursues player until end conditions are met

* Cooldown: After chase ends, enemy idles for a period then teleports to patrol (`CooldownTask`)

* Return to Patrol: Enemy resumes patrol until next activation

### Class Diagram
<img width="788" height="707" alt="chaseTask" src="https://github.com/user-attachments/assets/23a4c95c-bbf3-40ce-acce-96448001577a" />
