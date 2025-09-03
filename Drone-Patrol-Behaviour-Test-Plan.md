To validate patrol behaviour of drones we need to test `PatrolTask` (walk route and wait at waypoints) and `Cooldown Task` (post-chase recovery). Patrolling drones also have a `ChaseTask` (same as ghost NPCs). We must test its integration boundary (i.e. that `chaseEnd` event transitions into cooldown and patrol resumes).

`PatrolRouteComponent` and `SpawnPositionComponent` provide route and spawn data, respectively. The test plan for these can be found at [[Drone Entities Test Plan | Drone Entities Test Plan]].

In terms of task handover, the expected loops are:

Patrol -> Chase -> Cooldown -> Patrol -> ....

Patrol -> Chase -> Cooldown -> Chase -> ....


We want to avoid this: Patrol -> Chase -> Patrol (Cooldown should intervene)


## PatrolTask
Goal: Move along waypoints in order, wait at each point for the configured waitTime, and reverse direction (ping-pong) at ends. Low priority task that is the default behaviour for drones. For unit tests in `PatrolTaskTest`, game time is mocked with Mockito to enable stepping time.

### start
This method gets a copy of the route from `PatrolRouteComponent`, sets up wait and movement subtasks, targets waypoint[0] and triggers `"patrolStart"`. The `shouldTriggerEvent()` test verifies that starting the task fires this event. The `startsMovingToFirstWaypoint()` test asserts that after a patrol is created and starts for the first time, the target waypoint is set to index 0 of the patrol route and the entity is moving towards it.

### update
This method should swap the movement subtask for the wait subtask when a waypoint is reached, then swap from wait to movement after `waitTime` elapses. Also advances the target index (with ping pong behaviour at ends). This is verified in the `swapsToWaitAfterMovement()` test, which manually set the owner entity's position via `entity.setPosition()` alongside a `waitTime` of 0. Getter methods from `PatrolTask` like `getTargetWaypoint()`, `getIndex()`, `isWaiting()` and `isMoving()` were used to assert the status of subtasks and index progression after consecutive updates. The `pingPongAtEnds()` test verifies that the index is advanced correctly and the actual "walked" route reflects the correct ping pong behaviour. This was achieved with getter methods again, including `isMovingForward()` to assert the direction of the patrol at a given time. 

### stop
This method stops the current subtask and marks it as `INACTIVE`. The `stop_makesTaskInactive()` verifies this behaviour by inspecting `getStatus()` after calling `stop`.

### getPriority
The `hasLowPriority()` test verifies that the priority of patrol tasks is 1.

### Edge Case: Single Step Patrol
The `handlesSingleStepPatrol()` test verifies that for a single waypoint patrol, the subtasks cycle between movement -> wait -> movement at index 0.