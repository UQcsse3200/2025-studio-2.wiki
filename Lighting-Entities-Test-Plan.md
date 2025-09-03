# Lighting Entities Test Plan
To test lighting entities all the components and factory that is responsible for constructing them have to be tested. Specifically these include: `ConeLightComponent`, `ConeDetectorComponent`, and `LightFactory`.


## ConeLightComponent
Stores and manages a Box2DLight `ConeLight` tied to an entity. Most of the behaviour is testable with mocks with a few bits being sanity-checked visually.

### `create`

This method creates and registers a `ConeLight` with the current `RayHandler`, binds it to the entities transform, and applies all initial parameters (rays, color, distance, direction, and cone width). The actual creation of the ConeLightComponent is mainly tested within the LightFactory tests, only the component specific methods are tested for the individual components.

### `update`

The `update` method is where all of the physics calculations happen for the lights movement, this includes rotating, kinetic motion and staying connected to the attached entities position. This is tested with both `shouldMoveEntityWithVelocityAndDeltaTime()` and `setVelocityZeroShouldStopMovement()` tests. Firstly in the tests both the `RayHandler` and `ConeLight` constructors are mocked to ensure they function normally but not throw all the null pointer errors when initialising. Then a `GameTime` object is mocked and forced to return `0.5f` when `getDeltaTime()` is called, this is then registered with the `ServiceLocator` so it can be used in the physics calculations. A new entity is spawned and a `ConeLightComponent` is attached with some random parameters and an initial velocity. The entity is then forcefully created and updated once to allow the position to change based upon the velocity. Because the delta time is constant and the velocity is known, the new position of the entity is then checked against the correct next position after one update. The other test follows a similar process except is furthered by running `setVelocityZero()` and then checking that the entity stops moving after.

### `dispose`

This method is run to have a way to safely dispose and release the `ConeLight` resources. It's tested with `disposeWithoutLightShouldNotThrow()` and `disposeWithLightShouldCallDisposeOnConeLight()` which ensures that when disposing a `ConeLightComponent` without a `ConeLight` (if this somehow happens) the method doesn't throw an error. The other test ensure that the `ConeLight` is being disposed of correctly by running the proper method (`remove()`). The first test start off the same by mocking the constructor of the `RayHandler` and `ConeLight`, it then creates a new entity with a `ConeLightComponent` attached and forcefully creates the entity. It then forces the entity into a "no light" state where it gets the coneLight field within the component and makes the field accessible, then sets it to null. We then run `dispose()` on the component and ensure that it doesn't throw an error. The second test follows a similar structure but rather it just calls `dispose()` without removing the light and then checking that `remove()` is run on the `ConeLight` which removes it from the RayHandler and disposes it.


## ConeDetectorComponent
This component is responsible for determining whether a target `Entity` is within the light cone and unobstructed (via physics raycast). It then triggers `"targetDetected"` and `"targetLost"` based on visibility.

### `create`

The main function of the create method within this component is to attach some import things like the `PhysicsEngine` and `ConeLightComponent`, and also to check if there is a `ConeLightComponent` on the host entity. This is tested with the `shouldRequireConeLightComponentOnSameEntity()` test, where within a host and target entity are generated, a new `ConeDetectorComponent` is made with the target entity and then added onto the host entity. Then the `create()` method is forcefully called and it's checked whether an error is thrown as no `ConeLightComponent` is attached on the entity.

### `update` / `isDetected`

Both of the following methods can be tested together as they go hand in hand. The `update()` method is used to test whether the target entity is within the light cone and thus being "detected". `isDetected()` is just a getter method for the internal `detected` boolean. These are tested with the following tests: `detectsTargetWhenWithinConeAndUnblocked()`, `doesNotDetectOutsideAngleOrDistance()`, `noLightMeansNoDetection()`. We first start by mocking the `RayHandler` and `ConeLight` constructors once again to avoid errors and still have them be semi-usable, then a new light entity is made with a `ConeLightComponent` and `ConeDetectorComponent`. With the mocked `PhysicsEngine` we can't actually do the raycast so the output needs to be set accordingly, here because we are testing if the line-of-sight to the target is unblocked we make the raycast operation return false (meaning it didnt hit anything). The listeners are then setup to change some boolean variables and the entity is created. The entity is updated one tick allowing the detection method to run, the output is then checked to make sure the target entity was detected. The next test is similar but this time it's making sure that the target entity is not detected when outside of the light cone. The setup is similar but this time it's first tested that the target is outside of the cones distance and then when the target is within the right distance but outside the angle of the cone. Lastly a simpler test is used to ensure that if no `ConeLight` is within the `ConeLightComponent` then the detection returns false instead of any errors. This test is setup the same but then forcefully removes the `ConeLight` from the private field, setting it to null, and then running the `update()` on the host entity. We then check that the output is false.


## LightFactory

The LightFactory is responsible for building the light entities and wires the behaviour of the security light with direction-driven colour changes. It consists of static methods which create and return the entity with all components attached.

### `createConeLight`

The goal of this method is to create a static cone light entity with a `ConeLightComponent` configured with the provided parameters. This is tested with `createConeLight_buildsAndStoresCorrectArgs()`. Initially the `RayHandler` and `ConeLight` constructors are mocked again to avoid the null pointer error and to avoid the `RayHandler` from tapping into different rendering services which aren't available in testing. The args for the `ConeLight` are also captured and added into a list. Some initial values for the light are defined and then using the `LightFactory` a static cone light is configured and the entity is forcefully created. We then check that the only one `ConeLight` was created by checking the size of the captured args list, then all of the args used to create the `ConeLight` are checked against our initial values to ensure everything was constructed correctly. Finally the stored `ConeLight` in the entity is checked against the constructed `ConeLight` ensuring they're the same.

### `createRotatingConeLight`

This method is very similar to the first except it has a constant angular velocity applied to it. As such only the new angular velocity component needs to be tested, this is done using `createRotatingConeLight_updatesDirectionCorrectly()`. In this test it starts off similarly with both constructors being mocked, then a new rotating cone light entity is made with `createRotatingConeLight()`. A new `GameTime` class is mocked and set to only return `1f` when `getDeltaTime()` is called, the `GameTime` is then registered with the `ServiceLocator` so it can be used in physics calculations. The light component is then updated to allow the calculations to take place and rotate the light, which is then verified by manually calculating the correct direction degree and comparing that to the lights.

### `createSecurityLight`

Again this method is very similar to the static light cone entity but this time with a `ConeDetectorComponent` also. This is tested using the `createSecurityLight_switchesColorsOnEvents()` test where it initialises a new security light entity with `createSecurityLight()`. It then gets the `ConeLight` object attached to the entity and forcefully triggers the corresponding events that detects and loses sight of the target entity. We then verify that the `ConeLight` object is changing colours accordingly (from green to red and back again).


