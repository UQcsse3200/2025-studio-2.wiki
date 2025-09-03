To validate patrol behaviour of drones the required test coverage spans the following tasks: `PatrolTask`, `CooldownTask, `ChaseTask`.

They can interact like this: Patrol -> Chase -> Cooldown -> Patrol -> ...

Or like this: Patrol -> Chase -> Cooldown -> Chase -> Cooldown -> ...

But we want to avoid this: Patrol -> Chase -> Patrol

`PatrolRouteComponent` and `SpawnPositionComponent` are also relevant here, since the tasks call from them frequently. The test plan for these is covered separately at (link).

## PatrolTask
Goal: Move along waypoints in order, wait at each point for the configured waitTime, and reverse direction (ping-pong) at ends. Low priority task that is the default behaviour for drones.

###
