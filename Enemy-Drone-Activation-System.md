# Enemy Chase Activation System
The enemy activation system determine how AI-controlled enemies transition from idle or patrol behaviour to actively chasing a player based on external triggers, and then return to their original state. Unlike purely proximity-based systems, this system allows event-driven activation via a security light while maintaining distance and line-of-sight (LOS) logic for stopping the chase.

## Overview

* Enemies are no longer purely proximity-driven; chase tasks are activated by signals from external entities.
* Once activated, enemies maintain standard LOS and chase distance rules to decide whether to continue or stop chasing.
* After a chase ends, enemies return to idle or patrol behaviour through a cooldown mechanism.

## Key Features

* Event-driven activation: Enemies subscribe to external `"targetDetected"` events from security lights.

* Proximity-based cooldown: Ensures enemies return to idle/patrol after chasing, preventing premature resets.

## Core Components
### ChaseTask
`ChaseTask `is a priority-based AI task that governs enemy pursuit behaviour. Can be activated via events or proximity triggers

Responsibilities:
* Move the enemy toward the target using MovementTask.
* Enforce chase distance checks.
* Trigger `"chaseStart"` and `"chaseEnd"` events.

Key Methods:
`activate()`: Enables event-driven chase.
`getPriority()`: Returns current priority based on activation, LOS, and distance.
`stop()`: Stops movement and triggers cooldown.

Usage Example:
```ChaseTask chaseTask = new ChaseTask(target, 10, 5f, 10f);
aiComponent.addTask(chaseTask);
securityLight.getEvents().addListener("targetDetected", e -> chaseTask.activate());
```

### CooldownTask
Handles returning enemies to idle or patrol state after a cooldown period when a chase ends. Ensures enemies reset to a known state.

Responsibilities:
* Waits for a configured cooldown duration.
* Teleports the enemy back to the start of a patrol route (`PatrolRouteComponent`) or spawn position (`SpawnPositionComponent`).
* Fires "`cooldownStart`" and "`cooldownEnd`" events for animations or effects.

Usage Example:
```CooldownTask cooldownTask = new CooldownTask(3f);
enemy.getEvents().addListener("chaseEnd", cooldownTask::activate);
aiComponent.addTask(cooldownTask);```

### EnemyFactory Integration
EnemyFactory creates AI-enabled enemies preconfigured with ChaseTask and CooldownTask.

Usage Example:
```Entity enemy = EnemyFactory.createDrone(player, spawnPosition, securityLight);```


* `createDrone(...) `attaches `ChaseTask` and `CooldownTask`.
* Subscribes to `"targetDetected" `events from `securityLight`.

## Behaviour Flow
1. Enemy idle/patrols via tasks like `PatrolTask`.
2. Security light detects player → emits `"targetDetected"`.
3. `ChaseTask.activate()` is called → enemy begins chasing.
4. Distance logic continuously evaluated → enemy stop chasing if player moves out of range.

"chaseEnd" triggers CooldownTask → enemy returns to patrol.

Flow Summary:

`Idle/Patrol -> Event Activation -> Chase -> Distance/LOS Stop -> Cooldown -> Idle/Patrol`

## Dependencies

Security Light Factory / Puzzle System:
* Chase activation depends on `"targetDetected"` events emitted by security light entities.
* AI subscribes via `Entity.getEvents().addListener(...)`.

## Notes

* Current implementation combines event-driven activation with proximity enforcement for cooldown to prevent premature returns.

* Allows multiple AI tasks (patrol, chase, cooldown) to coexist without tightly coupling behavior to a single trigger.