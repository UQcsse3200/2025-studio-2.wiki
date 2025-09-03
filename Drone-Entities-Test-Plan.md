To achieve full coverage when testing enemy drone entities, the `EnemyFactory` class and all supporting components must be tested. Specifically, the new components introduced were `SpawnPositionComponent`, `PatrolRouteComponent` and `DroneAnimationController`. The test plan for drone-related AI tasks can be found [here] (add link). 

## EnemyFactory Class
This factory builds the baseline drone, patroller drone and bomber drone.

### createDrone
This method is responsible for creating the baseline drone, which extends the private helper `createBaseEnemy`. Unit tests in `EnemyFactoryTest` first verify that the entity created by this method has all the base enemy components attached (physics, physics movement, collider, hitbox, touch attack and AI task components). These tests also check for the presence of the baseline drone animations, animation controller and correct combat stats read from the enemy configuration file. This method will be used to create multiple drone entities across different game areas, so a `createDrone_isIdempotent` test was also included which ensures returned drones are distinct entities with distinct AI task components. 