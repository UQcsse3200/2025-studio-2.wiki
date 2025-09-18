To achieve full coverage when testing enemy drone entities, the `EnemyFactory` class and all supporting components must be tested. Specifically, the new components introduced were `SpawnPositionComponent`, `PatrolRouteComponent` and `DroneAnimationController`. This test plan validates the factory wiring and initialisation of all necessary components for drone entities. Behaviour driven by AI tasks (e.g. `PatrolTask`) is covered in [[Enemy AI Behaviour Test Plan | Enemy AI Behaviour Test Plan]].

## EnemyFactory Class
This factory builds the baseline drone, patroller drone and bomber drone by adding necessary components, animations and AI tasks.

### createDrone
This method is responsible for creating the baseline drone, which uses the private helper `createBaseEnemy`. The `createDrone_hasBaseEnemyComponents()` test verifies that the entity created by this method has all the base enemy components attached. The `createDrone_hasAnimations()` and `createDrone_hasAnimationController()` tests check whether it is configured with the right animations for idle and chasing behaviour. Spawn position is verified with `createDrone_addsSpawnPosition()` and `createDrone_doesNotAddNullSpawnPos()`. To check that it has been configured with the correct drone enemy combat stats, we test with `createDrone_hasCorrectCombatStats()`. Finally, since this method is used to create multiple drone entities across different game areas, an additional test confirms that distinct entities are returned with distinct AI task components at each call (`createDrone_returnsDistinct()`).

### createPatrollingDrone
This method creates a drone that follows a predefined patrol route (when not engaged with the player). It attaches a `PatrolRouteComponent` to a baseline drone entity, which is used by a Patrol Task. The `patrollingDrone_hasPatrolRouteComponent()` test verifies that this component is attached and the `patrollingDrone_storesWaypointsInOrder()` test compares the original route array with the stored one, verifying that order and values are preserved. The `patrollingDrone_hasSpawnPosition()` verifies that a `SpawnPositionComponent` is correctly initialised with the first waypoint as the spawn position.

### createBomberDrone
This method creates a bomber-style drone that hovers/chases and performs bomb attacks under certain conditions. The current implementation of bomber drones uses a different chase task variant and the method calls `createBaseEnemy()` not `createDrone()`. As a result, we have to verify again that base enemy components are correctly attached via a `createBomberDrone_hasBaseEnemyComponents()` test. The animations and animation controller are verified with `createBomberDrone_hasAnimations()`, `createBomberDrone_startsOnFloatAnim()` and `createBomberDrone_hasAnimationController()`, asserting that an extra 'drop' animation exists for bomb drops. The attached spawn position and combat stats components are verified with the following tests: `createBomberDrone_addsSpawnPosition()`, `createBomberDrone_doesNotAddNullSpawnPos()`, `createBomberDrone_hasCorrectCombatStats()`. Finally, the `createBomberDrone_returnsDistinct()` checks that different calls to this method result in distinct entities with distinct AITaskComponents.

## SpawnPositionComponent
This component stores an entity's fixed spawn position in world coordinates, ensuring that the value cannot be mutated externally.

### Constructor
Unit tests cover null safety, ensuring that the constructor rejects a null spawn position via the `constructorRejectsEmptySpawnPos()` test. The `constructorCopiesSpawnPos()` test verifies that mutating the original `Vector2` used to construct the component does not affect the stored spawn position.

### getSpawnPos
the `getSpawnPos_returnsCopy()` test checks that calls to this method return a defensive copy. This ensures mutations to the returned vector do not affect the internal state of the component.

## PatrolRouteComponent
This component stores an array of patrol waypoints for an enemy. Testing validated that defensive copies are created at construction and on all getters to prevent external mutation.

### Constructor
Unit tests assert that null or empty routes are rejected when initialising this component. The corresponding tests are: `constructorRejectsEmptyWaypoints()`, `constructorRejectsNullWaypoints()`, `constructorRejectsNullWaypoint()`. The `constructorCopiesWaypointsNoRefs()` test verifies that any mutations on the original route vector after the component is constructed do not change the internal state. Routes consisting of more than one waypoint preserve order and values.

### numWaypoints
This method returns the number of waypoints in a patrol route. This is checked by the `numWaypoints_returnsCorrectLength()` test.

### patrolStart
This method returns the first point of a patrol. There are two unit tests checking this method specifically: The `patrolStart_returnsCopy()` test verifies that a defensive copy of the starting waypoint is returned, preventing external mutations. The `patrolStart_equalsFirstWaypoint()` test checks that patrol start corresponds to the first waypoint in the route.

### getWaypointAt
Unit tests for this method check bounds and verify that the method throws an `IndexOutOfBoundsException` for negative indices or indices greater than length of the route (`getWaypointAt_throwsOutOfBounds()` test). They also check that modifying the returned waypoint does not change in the internal state since the getter makes a copy (via `getWaypointAt_returnsCopy()`).

### getWaypoints
This method is used to retrieve a copy of all the waypoints. Unit tests assert that repeated calls return distinct arrays (`getWaypoints_returnsFreshArray()` test) and that modifying any returned waypoint does not affect the internal state (`getWaypoints_returnsCopy()` test).

## DroneAnimationController
This component listens for drone state events and switches the active animation on the attached `AnimationRenderComponent`. Each event (`wanderStart`, `chaseStart`, `patrolStart`, `dropStart`) should trigger the expected animation. For testing, the `AnimationRenderComponent` is mocked to avoid asset loading and rendering concerns. The mocked animator is attached to a test entity, along with `DroneAnimationController`, then `create` is called on the entity. The tests use Mockito to assert that the controller correctly calls `animator.startAnimation(NAME)` with the correct animation name based on the event that is triggered. These tests are `chaseStart_playsAngryFloat()`, `wanderStart_playsFloat()`, `patrolStart_playsFloat()` and `dropStart_playsFloat()`.

The `correctAnimationsCalledForSequence()` test verifies that when consecutive "chaseStart", "dropStart", "chaseStart" events are fired, the controller responds by triggering the corresponding animations ("angry_float" twice, "drop" once, "float" never).

An additional `sameEventDoesNotRestartAnim()` test validates the behaviour of the `setAnimation` helper, which checks the name of the current animation before setting to avoid repeated startup of the same animation.