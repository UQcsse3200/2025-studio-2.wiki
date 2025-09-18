
The enemy activation system determines how AI-controlled enemies transition from idle or patrol behaviour to actively chasing a player based on external triggers, and then return to their original state. Instead of tying detection to the enemy itself, detections happen in security systems (e.g. security cameras and cone lights), which emit events that are relayed via an `ActivationComponent`.

For chase movement and end conditions, see the Chase System page.

## Overview
* Activation is event-driven, meaning enemy behaviours are enabled or disabled in response to security system detections. This is a new change that overrides the original proximity-driven chase behaviour.

* Actual task logic lives inside `ChaseTask`, `CooldownTask` and `PatrolTask`.

* The activation system **does not** manually stop or start tasks. This remains the responsibility of the `AITaskComponent`. Instead, the priority of tasks are changed to ensure the AI task scheduler selects the appropriate one at a given time.

* Once activated, enemies maintain standard LOS and chase distance rules to decide whether to continue or stop chasing.

* After a chase ends, enemies return to idle or patrol behaviour after a cooldown period (idle wait then teleport to spawn).

## Event Contract
* Security systems emit on the **security camera/light entity**:
    * `targetDetected(Entity target)`
    * `targetLost(Entity target)`
* Enemies expose activation events on the enemy entity
    * `enemyActivated`
    * `enemyDeactivated`

`ActivationComponent` bridges these by subscribing to the camera's events and re-triggering them on the owner entity.

**Note:** 

`enemyDeactivated` is exposed by `ActivationComponent` but not currently consumed by `ChaseTask` or `CooldownTask`. Both tasks handle their own deactivation internally (`ChaseTask` via end conditions and `CooldownTask` after teleport/respawn).

This event exists as a hook for potential future use (e.g. forcing immediate deactivation from external systems). If desired, factories _could_ wire it to `chase.deactivate()` or `cooldown.deactivate()`. The result would be immediate deactivation of chase once the player left the security camera detection zone.

## Core Components
## ActivationComponent
Links an enemy to a security camera by ID and relays its detection events to the enemy's event bus.

**Key Behaviour**
* `create()` attempts to link immediately; if the camera isn't spawned yet, it retries in `update()`. This handles spawn-order races.
* On `targetDetected`, `enemyActivated` is triggered on the owner entity.
* On `targetLost`, `enemyDeactivated` is triggered on the owner entity.
* `isLinked()` can be used for debug/tests

**Usage**

Attach this component at spawn time in game areas.
```
enemy.addComponent(new ActivationComponent("camera-1"));
```

**Event Wiring in Enemy Factory**

Enemy factory subscribes to the enemy's own events and toggles task priority:
```
PatrolTask patrol = new PatrolTask(1f);
ChaseTask chase = new ChaseTask(target, 10f, 2f);
CooldownTask cooldown = new CooldownTask(3f);

enemy.getEvents().addListener("enemyActivated", () -> {
    chase.activate();      // eligible with priority 10
    cooldown.activate();   // lower priority (5) so chase wins when active
});

AITaskComponent ai = enemy.getComponent(AITaskComponent.class);
ai
    .addTask(chase)
    .addTask(cooldown);
```

Note that priorities are owner by each task.
* **Chase:** `getPriority()` = **10** while active and conditions OK; **-1** otherwise.
* **Cooldown:** `getPriority()` = **5** while active; **-1** otherwise.
    * The active priority is lower than active chase but higher than patrol.
* **Patrol:** `getPriority()` = **1**.
    * This is the fallback/default task for patrolling enemies.

### ChaseTask
This task governs enemy pursuit behaviour with proximity and LOS end conditions.

See Chase System for more details.

### CooldownTask
Handles returning enemies to idle or patrol state after a cooldown period when a chase ends. Ensures enemies reset to a known state.

See Cooldown System for more details.

### PatrolTask
This is the baseline behaviour for patrolling enemies. They move between predefined waypoints until activated.

See Patrol System for more details.

## Behaviour Flow
1. Enemy idle/patrols via tasks like `PatrolTask` with low priority
    * Emits `patrolStart`

2. Security camera detects player
     * Emits `"targetDetected(target)"`

3. Enemy activation
    * `ActivationComponent` fires `enemyActivated`
    * Factory listeners call `chase.activate()` and `cooldown.activate()`
    * Cooldown is always pre-empted by chase

4. Chase
    * `ChaseTask` owns control until end conditions fail (handled inside task)
    * Emits `chaseStart`
    * End conditions continuously evaluated → deactivates if player moves out of range or LOS

6. Cooldown after Chase
    * Emits 'chaseEnd' and 'cooldownStart' in same tick
    * Enemy idles in position for specified wait time
    * Emits 'teleportStart' mid cooldown when teleport subtask begins
    * Respawns to patrol waypoint or spawn position after teleport animation plays

7. Patrol
    * Fallback to default patrol (or idle) behaviour
    * Emits 'cooldownEnd' and 'patrolStart' in same tick

Flow Summary:

`Idle/Patrol -> Event Activation -> Chase -> Distance/LOS Stop -> Cooldown -> Idle/Patrol`


## Additional Notes
* Spawn-order safe: `ActivationComponent` retries linking in `update()` until the camera exists

* Multiple cameras: You can attach multiple `ActivationComponent`s (one per ID) if you need multi-source activation

* Animations: Enemies fire `patrolStart`, `chaseStart`, `cooldownStart` and `teleportStart` for VFX/animation

## Sequence Diagram
 
<img width="1069" height="1433" alt="activation" src="https://github.com/user-attachments/assets/e0c9fb47-81c1-43b7-892f-b44ffb34d060" />

