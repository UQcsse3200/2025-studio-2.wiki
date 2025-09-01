The EnemyFactory provides static methods for creating enemy entities (e.g. drones) with their required components.

## Design
* Loads config values from `EnemyConfigs`
* Attaches standard components such as `CombatStatsComponent`, `PhysicsComponent` and animation controllers.
* Adds AI tasks to the `AITaskComponent` (patrol, chase)
* Attaches enemy-specific components like `PatrolRouteComponent`

## Expected Behaviour
* Enemies created via factories will spawn with their correct base stats, animations and components
* Behaviour on the map depends on tasks. Patrolling drones patrol between waypoints and chase the player when in range, normal drones stay idle if not chasing.

## Example Usage
Create a drone that stays idle or chases the player
```
Entity drone = EnemyFactory.createDrone(player);
spawnEntityAt(drone, spawnPos, true, true);
```
Create a drone that patrols a route (supplied as Vector2[] of waypoints) unless chasing
```
Entity patrolDrone = EnemyFactory.createPatrollingDrone(player, patrolRoute);
spawnEntityAt(patrolDrone, spawnPos, false, false); 
```

## Events/Interactions
* Interacts with `AITaskComponent` to decide between patrol and chase
* Will later integrate with minimap and enemy reset systems