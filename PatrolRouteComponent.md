The `PatrolRouteComponent` stores an ordered list of waypoints that define an enemy's patrol route on the map.

## Design
* Initialised with an array of `Vector2` waypoints
* Provides getter methods to query the number of waypoints, retrieve them and get the starting position (`waypoint[0]`)

## Expected Behaviour
* Adding this component to an entity means it can be given patrol behaviour by AI tasks
* `PatrolTask` requires entities with `PatrolRouteComponent` to access the waypoints

## Example Usage
```
Vector2[] route = {new Vector2(0, 0), new Vector2(1, 0), new Vector2(2, 0)};
enemy.addComponent(new PatrolRouteComponent(route));
```
For ease of use in `ForestGameArea`, we can use `terrain.tileToWorldPosition()` to convert GridPoint2 points to Vector2 form:
```
Vector2[] route = {new Vector2(terrain.tileToWorldPosition(new GridPoint2(8, 11)))}
```