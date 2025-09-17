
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

enemy.getEvents(),.addListener("enemyActivated", () -> {
    chase.activate();      // eligible with priority 10
    cooldown.activate();   // lower priority (5) so chase wins when active
});

AITaskComponent ai = enemy.getComponents(AITaskComponent.class);
ai
    .addTask(chase)
    .addTask(cooldown);
```

Note that priorities are owner by each task.
* Chase task's `getPriority()` returns 10 while active (and conditions OK), or -1 when inactive/end conditions are met.
* The active priority of the Cooldown task is 5, lower than active chase but higher than patrol.
* Patrol task has the lowest priority (1) as this is default behaviour.

### ChaseTask
`ChaseTask `is a priority-based AI task that governs enemy pursuit behaviour.

See Chase System for more details.

### CooldownTask
Handles returning enemies to idle or patrol state after a cooldown period when a chase ends. Ensures enemies reset to a known state.

See Cooldown System for more details.

## Behaviour Flow
1. Enemy idle/patrols via tasks like `PatrolTask` with low priority.
2. Security camera detects player → emits `"targetDetected(target)"`.
3. Activation
   * `ActivationComponent` fires `enemyActivated`
   * Factory listeners call `chase.activate()` and `cooldown.activate()` (cooldown is always pre-empted by chase)
4. Chase running: `ChaseTask` owns control until end conditions fail (handled inside task)
5. Distance logic continuously evaluated → enemy stop chasing if player moves out of range.
6. Cooldown takes over, handling idle wait then teleport to spawn point
7. Enemy falls back to `PatrolTask`

Flow Summary:

`Idle/Patrol -> Event Activation -> Chase -> Distance/LOS Stop -> Cooldown -> Idle/Patrol`


## Extra Info
* Spawn-order safe: `ActivationComponent` retries linking in `update()` until the camera exists
* Multiple cameras: You can attach multiple `ActivationComponent`s (one per ID) if you need multi-source activation
* Animations: Enemies fire `patrolStart`, `chaseStart`, `cooldownStart` and `teleportStart` for VFX/animation
