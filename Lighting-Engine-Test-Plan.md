# Lighting Engine Test Plan
To test the lighting engine both the LightingService and LightingEngine class need to be tested to ensure full coverage. The engine is responsible for configuring and driving Box2DLight's RayHandler and rendering with the game camera, the service is a think access layer used by entities/factories.

## LightingService Class
This class is a very simple service wrapper giving global access to the engine (used via ServiceLocator) As such it only contains one method besides the constructor:

### `getEngine`

Tested in unit test `getEngine_shouldReturnInjectedEngine()` by verifying that the method does in fact return the same engine which it is initialised with. A mock engine is created and then is used within the lighting service constructor. It is then checked that the initial mock engine is equal to the same engine that's returned by `getEngine()`.

## LightingEngine Class
This class has a similar nature to the LightingService but rather it wraps a `RayHandler` and `CameraComponent` and handles render/disposal.

### `getRayHandler`

The goal of this method is to expose the configured `RayHandler` to other systems. This is verified by testing that it returns an injected mocked instance of a `RayHandler` using the package-private injectable constructor. It ensure that the `RayHandler` returned is not null. This is tested in the `renderShouldUseCameraMatrixAndUpdate()` test.

### `render`

The render method is tested using the `renderShouldUseCameraMatrixAndUpdate()` where it tests whether the correct camera matrix is being used and that the Box2DLight's pipeline is advanced each frame. This is checked by once again mocking a `RayHandler` and injecting it into a new `LightingEngine` instance. The render method is called and then it's verified that the combined matrix is the same that's on the camera component and that `updateAndRender()` is called (advancing the render pipeline for Box2DLight). A visual check is then performed in game to ensure that a light cone is updated every frame and respects the camera's movements.

### `dispose`

Here we are simply checking that if the dispose method is called on the LightingEngine then the RayHandler's internal dispose method is also called. This is done by once again setting up a mocked `RayHandler` and new `LightingEngine` instance, calling the `dispose()` method on the `LightingEngine` and then verifying that the dispose method was called on the `RayHandler` also.
