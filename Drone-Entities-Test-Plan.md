To achieve full coverage when testing enemy drone entities, the `EnemyFactory` class and all supporting components must be tested. Specifically, the new components introduced were `SpawnPositionComponent`, `PatrolRouteComponent` and `DroneAnimationController`.

## EnemyFactory Class
This factory builds the baseline drone, patroller drone and bomber drone by adding necessary components, animations and AI tasks. For a detailed overview of how the drone-related AI tasks were tested, see (link to drone tasks test plan).

### createDrone
This method is responsible for creating the baseline drone, which uses the private helper `createBaseEnemy`. Unit tests verify that the entity created by this method has all the base enemy components attached, along with animations, drone animation controller, correct combat stats and spawn position. Since this method is used to create multiple drone entities across different game areas, an additional test confirms that the distinct entities are returned with distinct AI task components at each call. The drone's expected in-game behaviour was verified by observation after adding a `spawnDrone` helper in `ForestGameArea`.