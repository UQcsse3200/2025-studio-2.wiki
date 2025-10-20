## Overview
This is the  test plan for `MinimapService`.
The service is a responsible for managing the state of entities tracked on the minimap, including their markers and visual properties.
The tests will verify the correctness of all public methods related to entity tracking and marker management.

## Strategy
* **Unit Testing Framework:** JUnit with the Mockito extension.
* **Mocking:**
  * `MinimapDisplay` will be mocked to isolate the service's logic and verify interactions .
  * `Entity` and `Image` objects will be mocked as simple objects to represent tracked items and their markers.
*   **Verification Focus:** The tests will confirm:
  * Marker properties (image / color) can be updated for already-tracked entities.
  * Duplicate tracking requests are handled gracefully.
  * Entities and their markers are correctly added to and removed from the service's internal state.
  * Handles requests for untracked entities gracefully
  * The service's state is properly cleared upon disposal.

## Scenarios

The following scenarios are covered by the automated unit tests in `MinimapService`:

* **`shouldUpdateMarker()`**: Verifies that `setMarker` correctly replaces the `Image` associated with an entity when calling `removeMarker` for the old one and `addMarker` for the new one.
* **`shouldUpdateMarkerColor()`**: Verifies that `setMarkerColor` successfully calls the `setColor` method on the correct marker `Image`.
* **`shouldNotTrackSameEntityTwice()`**: Verifies that calling `trackEntity` multiple times for the same entity does not result in duplicate entries or multiple calls to `addMarker`.
* **`shouldTrackAndUntrackEntity()`**: Verifies that `trackEntity` adds an entity to the internal map and calls `addMarker` on the display and that `stopTracking` removes the entity and calls `removeMarker`.
* **`shouldHandleUntrackedEntityGracefully()`**: Verifies that the servoce gracufully handles the scenario where the the user tries to update the marker / remove an untracked entity.
* **`shouldClearEntitiesOnDispose()`**: Verifies that the `dispose` method clears the internal map of all tracked entities ensuring no memory is leaked.