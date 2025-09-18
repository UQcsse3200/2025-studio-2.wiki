Patrolling drones move along a defined set of waypoints on the map.
This behaviour is implemented with two key components:
* `PatrolRouteComponent`: stores the waypoints
* `PatrolTask`: makes the entity walk those waypoints, pausing between each

Together they give enemies reusable patrol behaviour that can be used alongside other tasks like chase and cooldown.

# PatrolRouteComponent
## Design
This component stores an ordered list of waypoints that define an enemy's patrol route on the map.
Provides getter methods to:
* Query the number of waypoints
* Retrieve the starting waypoint
* Access waypoints by index 

## Expected Behaviour
* Adding this component to an entity means it can be given patrol behaviour by AI tasks
* Without it, `PatrolTask` **cannot run**
* You can create a drone that already has this component attached with `createPatrollingDrone(target, route)` via `EnemyFactory`

## Example Usage
```
Vector2[] route = {new Vector2(0, 0), new Vector2(1, 0), new Vector2(2, 0)};
enemy.addComponent(new PatrolRouteComponent(route));
```
In `ForestGameArea`, we can convert grid tiles to world positions with:
```
Vector2[] route = {new Vector2(terrain.tileToWorldPosition(new GridPoint2(8, 11)))}
```

# PatrolTask
## Design
`PatrolTask` is an AI task that moves an entity along the route defined by `PatrolRouteComponent`.
It has `MovementTask` and `WaitTask` internally to handle the movement between waypoints and a pause between each one.
Requires `PatrolRouteComponent` to be attached to the entity.

## Expected Behaviour
* Enemy moves between waypoints, pausing at each one
* Ping-pong behaviour: At each end of the route, the enemy changes direction

Given a route {(0, 0), (1, 0), (2, 0)}, x positions will look like:
0 -> 1 -> 2 -> 1 -> 0 -> 1....

* Patrol continues indefinitely until interrupted by a higher-priority task like chase
* **Note:** Returning the enemy to the first waypoint after a chase is handled separately by a cooldown/return task.

Full behaviour: Patrol -> Chase -> Cooldown (return to first patrol waypoint) -> Patrol

## Example Usage
```
AITaskComponent ai = new AITaskComponent()
    .addTask(new PatrolTask(route, 1.5f)) // Wait time is 1.5f
    .addTask(new ChaseTask(player, 10, 3f, 4f));
enemy.addComponent(ai);
```