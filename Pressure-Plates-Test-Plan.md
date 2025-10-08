# Pressure Plates Test Plan
_As stated in the main wiki, box-only pressure plates are the only ones used in the game, so this test plan also focuses solely on them_

To test the box-only pressure plate components, the BoxPressurePlateComponent class and the PressurePlateFactory class need to be tested to ensure full coverage. The logic detecting entities standing above the plate and collisions is handled internally by BoxPressurePlateComponent and validated through unit tests and visual observation in the game.

## BoxPressurePlateComponent class
This class handles the internal logic of the box-only pressure plate entity, including detecting valid entities above it (such as the player or boxes), toggling its pressed/unpressed state, updating the texture, and triggering plate events. It is primarily tested through unit tests in the codebase and visual verification in game to ensure correct interactions and state changing.

```create```

Tested in create_initializesRenderer() to verify that the component and its required TextureRenderComponent are correctly initialised when the entity is created. Ensures that the renderer is not null and ready for state texture updates.

```setEntityOnPlate```

This is the core method that handles logic for detecting when entities are on or off the plate. It ensures only valid entities (players, moveable boxes or weighted boxes) positioned directly above the plate can activate it. The following tests confirm correct functionality:

* setEntityOnPlate_playerAbove_triggersPlatePressedAndReleased() tests that when a player entity is positioned directly above the plate, the platePressed event is triggered, the plate texture updates to pressed, and when the player leaves, plateReleased is triggered and the plate returns to its unpressed texture.

* setEntityOnPlate_boxAboveObstacleLayer_triggersPlatePressedAndReleased() confirms that a moveable box (with a collider on the OBSTACLE layer) correctly triggers platePressed and plateReleased events. Ensures only valid physics layers (OBSTACLE) activate the plate. Verified by checking that events are fired and the texture is updated when pressed and released.

* setEntityOnPlate_invalidEntity_doesNotTrigger() ensures that entities without recognised components (e.g. not a player or box) do not trigger any press or release events. Verified through Mockito’s verify to confirm no unexpected texture updates occur.

* setEntityOnPlate_multipleEntities_onlyReleasesWhenAllRemoved() ensures that if multiple valid entities are pressing the plate simultaneously (e.g. two boxes), the plate only triggers plateReleased when all entities have left. This is verified by triggering press for both entities, removing one at a time, and asserting that the release event only fires after the last one leaves.

* setEntityOnPlate_entityBelowPlate_doesNotPress() confirms that entities positioned below the plate do not trigger a press.

These tests collectively verify that only valid entities positioned directly above the plate can press it, that press/release logic is consistent, and that texture updates occur correctly. This method was also largely checked with visual observation in game to ensure that the plate is only pressed when expected, and the texture changes accordingly.

```isValid```

This method checks if the entity on the plate is valid to press it, and is called in the above method, so it's functionality is tested within the above methods (particularly invalidEntity_doesNotTrigger()) and also confirmed with visual observation in game as above

```isAbove```

This method checks the colliding entity is above the plate when attempting to press, and is only used in isValid, so like isValid, it's functionality is tested and confirmed in the tests for setEntityOnPlate (particularly entityBelowPlate_doesNotPress()) and confirmed in game with visual observation by checking plate cannot be pressed from the sides or below.

```setPressed```

This method controls the changing of texture when the pressure plate is pressed and triggers the events when pressed and released. Again, this method is called only in setEntityOnPlate so its functionality is tested in the tests for that method (particularly boxAboveObstacleLayer_triggersPlatePressedAndReleased() and playerAbove_triggersPlatePressedAndReleased()) and again, tested in game that when the plate is pressed an event is triggered correctly with another action occurring in game.

```updateTexture```

This is a helper method to update the texture of the plate depending on the pressed state, and is called in setPressed when the plate is pressed or released. It is ultimately called when setEntityOnPlate is calledd, so its functionality is confirmed via those tests. This was also visually confirmed in game by checking the texture correctly changes with the plate being pressed and unpressed.

```resetPlate```

Not currently in use anywhere in the game so does not require testing.

## PressurePlateFactory class

This class contains the entity creation logic for both standard player-activated pressure plates and box-only plates. Each method is tested via unit tests to confirm correct component assignment, physics configuration, and layer setup.

```createPressurePlate```

This method creates a standard pressure plate and was tested for baseline comparison.
* createPressurePlate_hasExpectedComponents() ensures the standard plate includes TextureRenderComponent, PhysicsComponent, ColliderComponent, and PressurePlateComponent, but not BoxPressurePlateComponent.
* createPressurePlate_isStatic() confirms the plate’s PhysicsComponent uses a static body type, ensuring it remains stationary in the world.
* createPressurePlate_isOnObstacleLayer() checks that the collider is correctly assigned to the PhysicsLayer.OBSTACLE, ensuring consistent collision behaviour.

These tests validate that normal pressure plates differ structurally from box-only variants and maintain correct setup.

```createBoxOnlyPlate```

This method constructs a box-only pressure plate, which should include a BoxPressurePlateComponent but not the PressurePlateComponent. Verified through the following tests:

* createBoxOnlyPlate_hasExpectedComponents() confirms all required components are present:
    * TextureRenderComponent
    * PhysicsComponent
    * ColliderComponent
    * BoxPressurePlateComponent
    * Ensures standard PressurePlateComponent is not present.

* createBoxOnlyPlate_isStatic() verifies that the physics body is StaticBody
* createBoxOnlyPlate_isOnObstacleLayer() ensures the collider is correctly placed on the OBSTACLE layer

These tests collectively ensure that both creation methods (createPressurePlate and createBoxOnlyPlate) produce correctly configured entities, each suited for their interaction type. The createBoxOnlyPlate method was also tested visually in game by spawning the plate and confirming that the player can collide with it, not walk over it and that the plate has a BoxOnlyPlateComponent by displaying all features involved with that.