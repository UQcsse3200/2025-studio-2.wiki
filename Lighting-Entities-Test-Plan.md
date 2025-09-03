# Lighting Entities Test Plan
To test lighting entities all the components and factory that is responsible for constructing them have to be tested. Specifically these include: `ConeLightComponent`, `ConeDetectorComponent`, and `LightFactory`.

## ConeLightComponent
Stores and manages a Box2DLight `ConeLight` tied to an entity. Most of the behaviour is testable with mocks with a few bits being sanity-checked visually.

### `create`

This method creates and registers a `ConeLight` with the current `RayHandler`, binds it to the entities transform, and applies all initial parameters (rays, color, distance, direction, and cone width). The actual creation of the ConeLightComponent is mainly tested within the LightFactory tests, only the component specific methods are tested for the individual components.

### `update`

The `update` method is where all of the physics calculations happen for the lights movement, this includes rotating, kinetic motion and staying connected to the attached entities position. This is tested with both `shouldMoveEntityWithVelocityAndDeltaTime()` and `setVelocityZeroShouldStopMovement()` tests. Firstly in the tests both the `RayHandler` and `ConeLight` constructors are mocked to ensure they function normally but not throw all the null pointer errors when initialising. Then a `GameTime` object is mocked and forced to return `0.5f` when `getDeltaTime()` is called, this is then registered with the `ServiceLocator` so it can be used in the physics calculations. A new entity is spawned and a `ConeLightComponent` is attached with some random parameters and an initial velocity. The entity is then forcefully created and updated once to allow the position to change based upon the velocity. Because the delta time is constant and the velocity is known, the new position of the entity is then checked against the correct next position after one update. The other test follows a similar process except is furthered by running `setVelocityZero()` and then checking that the entity stops moving after.

### dispose

This method is run to have a way to safely dispose and release the `ConeLight` resources. It's tested with `disposeWithoutLightShouldNotThrow()` and `disposeWithLightShouldCallDisposeOnConeLight()` which ensures that when disposing a `ConeLightComponent` without a `ConeLight` (if this somehow happens) the method doesn't throw an error. The other test ensure that the `ConeLight` is being disposed of correctly by running the proper method (`remove()`). The first test start off the same by mocking the constructor of the `RayHandler` and `ConeLight`, it then creates a new entity with a `ConeLightComponent` attached and forcefully creates the entity. It then forces the entity into a "no light" state where it gets the coneLight field within the component and makes the field accessible, then sets it to null. We then run `dispose()` on the component and ensure that it doesn't throw an error.