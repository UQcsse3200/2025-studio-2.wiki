To achieve full coverage when testing enemy drone entities, the `EnemyFactory` class and all supporting components must be tested. Specifically, the new components introduced were `SpawnPositionComponent`, `PatrolRouteComponent` and `DroneAnimationController`. This test plan validates the factory wiring and initialisation of all necessary components for drone entities. Behaviour driven by AI tasks (e.g. PatrolTask using PatrolRouteComponent) is covered in the Drone AI Tasks Test Plan (link).

## EnemyFactory Class
This factory builds the baseline drone, patroller drone and bomber drone by adding necessary components, animations and AI tasks.

### createDrone
This method is responsible for creating the baseline drone, which uses the private helper `createBaseEnemy`. Unit tests verify that the entity created by this method has all the base enemy components attached, along with animations, drone animation controller, correct combat stats and spawn position. Since this method is used to create multiple drone entities across different game areas, an additional test confirms that the distinct entities are returned with distinct AI task components at each call.

### createPatrollingDrone
This method creates a drone that follows a predefined patrol route (when not engaged with the player). It attaches a `PatrolRouteComponent` to a baseline drone entity, which is used by a Patrol Task. Unit tests verify that this component is attached and initialised with the provided waypoints (in order) and that the spawn position is set to the first waypoint.

### createBomberDrone


## SpawnPositionComponent

## PatrolRouteComponent

## DroneAnimationController