To validate patrol behaviour of drones we test `PatrolTask` (walk route and wait at waypoints) and `Cooldown Task` (post-chase recovery). Patrolling drones also use the base `ChaseTask`, so interactions with the new tasks must be verified (i.e `chaseEnd` event triggers the transition into cooldown then patrol resumes).

`PatrolRouteComponent` and `SpawnPositionComponent` provide route and spawn data, respectively. The test plan for these (covers immutability guarantees) can be found at [[Drone Entities Test Plan | Drone Entities Test Plan]].

In terms of task handover, the expected loops are:

Patrol -> Chase -> Cooldown -> Patrol -> ....

Patrol -> Chase -> Cooldown -> Chase -> ....


We want to avoid this: Patrol -> Chase -> Patrol (Cooldown must intervene)


## PatrolTask
Goal: Move along waypoints in order, wait at each point for the configured waitTime, and reverse direction (ping-pong) at ends. Low priority task that is the default behaviour for drones. For unit tests in `PatrolTaskTest`, game time is mocked with Mockito to enable stepping time.

### start
This method gets a copy of the route from `PatrolRouteComponent`, sets up wait and movement subtasks, targets waypoint[0] and triggers `"patrolStart"`. The `shouldTriggerEvent()` test verifies that starting the task fires this event. The `startsMovingToFirstWaypoint()` test asserts that after a patrol is created and starts for the first time, the target waypoint is set to index 0 of the patrol route and the entity is moving towards it.

### update
This method should swap the movement subtask for the wait subtask when a waypoint is reached, then swap from wait to movement after `waitTime` elapses. Also advances the target index (with ping pong behaviour at ends). This is verified in the `swapsToWaitAfterMovement()` test, which manually set the owner entity's position via `entity.setPosition()` alongside a `waitTime` of 0. Getter methods from `PatrolTask` like `getTargetWaypoint()`, `getIndex()`, `isWaiting()` and `isMoving()` were used to assert the status of subtasks and index progression after consecutive updates. The `pingPongAtEnds()` test verifies that the index is advanced correctly and the actual "walked" route reflects the correct ping pong behaviour. This was achieved with getter methods again, including `isMovingForward()` to assert the direction of the patrol at a given time. 

### stop
This method stops the current subtask and marks it as `INACTIVE`. The `stop_makesTaskInactive()` verifies this behaviour by inspecting `getStatus()` after calling `stop`. The additional `stop_haltsProgressionOnUpdate()` test asserts that the index does not advance further if `update` is called after `stop`.

### getPriority
The `hasLowPriority()` test verifies that the priority of patrol tasks is 1.

### Edge Case: Single Step Patrol
The `handlesSingleStepPatrol()` test verifies that for a single waypoint patrol, the subtasks cycle between movement -> wait -> movement at index 0.

## Cooldown Task
Goal: Enforce a recovery window when chasing stops (entity is idle for a specified `waitTime`) then reset to a safe reference point and hand back to patrol. For the testing, timing is driven deterministically by mocking `Gdx.graphics.getDeltaTime()`. Each test attaches a `CooldownTask` to an entity with an `AITASKComponent`, creates the entity then controls task with `start` and `update` calls.

### activate & getPriority
`activate()` arms the task so it becomes runnable with a priority of 2. Otherwise, priority is -1 (disabled). Test with `testPriorityActivation()` asserts -1, 2, -1 across activate/start/update.

### start
This method sets up the cooldown window by resetting the internal timer, stopping motion and disabling gravity. A `cooldownStart` event is fired, which is verified with the `testCooldownStartEventTriggered()` test that also asserts the status is `ACTIVE`. 

### update
Accumulates `deltaTime` then handles cooldown behaviour. `testTeleportAfterWait()` asserts teleport to `patrolStart()` and status `FINISHED` following `"cooldownEnd"`. `testCooldownEndEventTriggered()` asserts the end event and `FINISHED` status. The `testIncrementalUpdate()` confirms that multiple `update()` calls will accumulate time and end at the patrol start. `teleportsToSpawn_whenNoPatrol()` test ensures the spawn fallback is used when no route exists.

### stop
Cancels the current cooldown and resets the time. This is verified with `stop_resetsTimer()` test that shows after `stop()`, a new `start()` begins from time 0 and does not finish prematurely.


## Task Handover and Observation Checks
End-to-end patrol, chase and cooldown relies on proximity, activation and the task scheduler. For now, successful handovers are verified by events (`patrolStart`, `cooldownStart`, `cooldownEnd`, `chaseStart`) which can be manually triggered in unit tests. In addition, animation changes via `DroneAnimationController` serve as visual cues that the tasks have changed. Further verification can be performed using `LoggerFactory.getLogger` to log task handover at INFO level so that it is visible with `./gradlew run`.