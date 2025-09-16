# Security Cameras Test Plan

To test the security camera behaviour, components and factory involved in building them both `ConeLightPanningTaskComponent`, `SecurityCameraFactory` and `SecurityCamRetrievalService` need to be tested for full coverage. All previous lighting behaviour has already been tested and can thus be ignored in these tests.

## ConeLightPanningTaskComponent

Owns a child "lens" entity with a `ConeLightComponent` and handles the panning/tracking behaviour of the security cameras, pausing at bounds and reacting accordingly to detections. Throughout these test the `GameTime` object is mocked to return `1f` delta time, both the `RayHandler` and `ConeLight` constructors are mocked to avoid null pointers and other rendering service errors, and also the `ConeLight` is given a "stateful" presence which allows the `directionDeg` to be stored within the light so calculation can done properly. 

### `create`

This method is responsible for spawning/attaching the lens child entity and also setting up some of the initial config and calculations that only need to be touched once. This is tested using `createsAndRegistersLens_withRequiredComponents()`. Within this test a new security camera is created, then the lens child entity is taken from the `ConeLightPanningTaskComponent`, its then check to be not null and also that the `EntityService` list contains the lens entity (it was initialised properly in the create method).

### `update`

This method has most of the code where the calculations and logic is happening. It is responsible for panning the cone light accordingly and keeping it within the bounds specified. It's testing using `clampsExactlyAtBounds_noOverShoot()`, `flipsDirectionAtBounds_andMovesBackInsideRange()` and `update_shouldPanAsExpected()`. All of these tests are similar but test different things exactly, they all first start off creating a new security camera entity and then getting the lens entity which holds the `ConeLightComponent`. The first test is making sure that when panning the light never overshoots the bounds set, it does this with a while loop updating the entity until the light reaches the bounds. Then it ensures that after 1 and 2 more updates neither makes the light overshoot. The second test is similar however it checks to make sure the camera ends up bouncing back and going in the opposite direction at each bounds. Finally the third test is more of a general test that checks the calculations within the update method. This is simple to check as the delta time is fixed to `1f`.

### `dispose`

The dispose method is used in this component just to clean up the child entity. Because the lens entity is not registered within the `GameArea` it is not disposed of in the same way as all other entities. This is tested using `dispose_unregistersLensChildEntity()` and `dispose_doesntThrowAndRemovesSpecificLens()`. The first test just ensures that after creating a security camera entity and running `dispose()` on it, the size of the `EntityService` entity list is shorter than before running dispose. It in fact checks that the list is only 1 entity smaller as only the lens entity should be unregistered from the list and not the host entity. The other test ensures that after disposing the component the specific lens entity that the security camera creates is no longer in the entity list. It then checks that running dispose again throws no error.

## SecurityCameraFactory

This class is full of static methods and is responsible for creating and assembling the security camera entities. Throughout these test the `RayHandler` and `ConeLight` constructors were both mocked once again to avoid the same errors. Only the normal security camera types were tested in unit tests as the others (rotated and static cameras) are the same thing with different inputs so these were visually checked.

### `createSecurityCamera`

This method returns the created security camera after adding all of the required components needed to construct it as well as the required listeners to change the colour on detection. It's tested using `createSecurityCamera_buildsAndStoresCorrectArgs()` and `createSecurityCamera_changesColourWhenDetected()`. The first test ensures that all of the correct components were added onto both the parent and child entity of the security camera. It also captures the arguments used to construct the `ConeLight` with and checks that those are the same as the arguments used when constructing the camera. It then also checks that only one `ConeLight` is constructed and that the light stored within the lens child entity is the same light that was constructed. The second test is just ensuring that the `ConeLight` changes colours accordingly when a target is detected. It does this by forcefully triggering the corresponding event and then verifies that the mocked `ConeLight` runs the `setColor()` method on itself with the correct colour.

## SecurityCamRetrievalService

The retrieval service is responsible for returning registered security camera entities corresponding to the id specified. It also registers with the `ServiceLocator` to allow global access. A small private helper method is used in testing to get the private field storing the hash map within the service.

### `getDetectorComp`

This method returns the detector component on the registered security camera. It was tested using `getDetectorComp_returnsDetectorWhenRegistered()` and `getDetectorComp_getSecurityCam_returnsNullForUnknownId()`. The first test creates a new detector component and attaches it to an entity, the entity is then forcefully added into the hash map with the corresponding id. Then `getDetectorComp()` is run with the same id and the output is compared with the created detector component to ensure they're the same. The second test just confirms that when using an unknown id (no key in the hash map) `getDetectorComp()` returns null, similarly to if an entity is registered without a `ConeDetectorComponent` it also returns null.

### `getSecurityCam`

This method is similar to `getDetectorComp` but rather it returns the entity that the detector is attached to. This is tested the same way using `getSecurityCam_returnsSecurityCam()` and `getDetectorComp_getSecurityCam_returnsNullForUnknownId()`. Both tests work exactly the same as previously mentioned.

### `registerCamera`

This method is responsible for putting the key-value pair into the hash map. It's tested using `registerCamera_overwritesPreviousWithSameId()` which just ensures that if a key is the same then the value is overwritten. This is done by creating two security camera entities, assigning each a unique detector component but with the same id, and then adding them to the service one at a time. It's then checked that only the second camera added (most recent) is within the hash map and the other is not.





