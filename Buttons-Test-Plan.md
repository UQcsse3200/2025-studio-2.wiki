# Buttons Test Plan
To test the button components, both the ButtonComponent class and the ButtonFactory class need to be tested to ensure full coverage. The related ObjectContactListener that detects collisions with the player also needs to be tested to ensure that interactions between the player and button occur as expected.

## ButtonComponent Class

This class mainly contains internal logic of the button entity and is therefore mainly tested through unit tests in the codebase. The combination of all the methods in this class was tested by visually observing the game in progress and confirming that when the player was collided with the button and E was pressed, the expected behaviour of the button visually pushing in and out happened, and other events triggered.

```create```

This method is empty and doesn't require testing

```update```

This method is empty and doesn't require testing

```setPlayerInRange```

Tested in unit tests setPlayerInRange_setsPlayerCorrectly() and setPlayerInRange_nullColliderResetsState() by verifying the internal state is updated. For playerInRange it checks that true or false is set correctly depending if player is in range and checks that playerCollider is reset when playerInRange is null. In playerInteract_togglesButton() it also checks that an event listener is added to players "interact" event when a player is set in range. Tested also via observation in game that the player could not interact with the button while not collided with it, and could when they were.

```onPlayerInteract```

This method is tested in playerInteract_togglesButton() and playerInteract_doesNotToggleIfRight() by simulating the "interact" event and checking that the button state does toggle and that this doesn't happen when the player is to the right of the button. These tests are confirmed with the isPushed() method that returns the buttons state. Observing the game in progress it was also checked that when the button was interacted with, this could only be done from the left and it triggered the interact event causing either platforms to move and keys to spawn.

```toggleButton```

Tested in same methods as above (playerInteract_togglesButton() and playerInteract_doesNotToggleIfRight()) and verifies that when interacted with, isPushed variable changes and the TextureRenderComponent is updated (done by mocking the renderer). Observed the same as above by interacting with the button and ensuring that the visual entity changed between the pushed and unpushed images and renders correctly.

```setType```

This method is called in ButtonFactory.createButton() and confirmed via observing that the buttons are created with the correct images when a type is set (i.e. they are the correct colour associated with the type as expected). As there are no other internal differences in button types the colour is the only part that needs to be teested to confirm this method works as expected.

```setPushed```

Was created to use in testing to confirm other methods correctly change the isPushed variable. Tested in setPushed_setsState(), to confirm it correctly sets the isPushed variable.

```isPlayerInRange```

Was created to use in testing to confirm other methods correctly change the playerInRange variable. Verified as part of setPlayerInRange_setsPlayerCorrectly() and setPlayerInRange_nullColliderResetsState() to confirm it returns the correct information of whether or not player in range.

```getPlayerCollider```

Was created to use in testing to confirm other methods correctly change the playerCollider variable. Verified as part of setPlayerInRange_setsPlayerCorrectly() and setPlayerInRange_nullColliderResetsState() to confirm it returns or resets the correct player collider. 

```isPushed```

Was created to use in future implementations but is not currently being used so does not require testing.

## ButtonFactory Class
This class contains the creation logic for the button and was tested via unit tests that check all components are added correctly, and by visually observing that the buttons are created as expected on the game screen.

```createButton```

This method is tested using multiple unit tests to verify the button entity is configured correctly depending on the input parameter. The tests:
- test all components (TextureRender, Physics, Collider, Button) are present
- test for different button types ("platform", "door" and standard) and pressed/unpressed states
- test that the PhysicsComponent uses a static body type
- test that the ColliderComponent is assigned to the OBSTACLE physics layer

This ensures all components are correctly added and initialised. Also tested visually by observing that button creation in game works and that the button does not allow the player to walk through it.

## ObjectContactListener
the ObjectContactListener detects collisions between the player and the button. It contains logic for multiple collisions and is therefore just tested visually for the interactions between the button and the player. The following methods are just the ones associated with determining button collisions.

```beginContact```

This method calls getEntityFromFixture and setPlayerInRangeOfButton if the entities that collide are a player and a button. Tested by observing that when player collides with button, E can be pressed to trigger button being pushed (meaning entities were correctly identified and the player was set in range). Also observed that when player collides with a different entity and the interact key E pressed, the button does not push (meaning no incorrect collisions were detected).

```endContact```

This method calls getEntityFromFixture and setPlayerInRangeOfButton if the entities that are ending the collision are a player and a button. Tested by observing that when player leaves a collision with a button, E can be pressed and won't trigger the button being pushed (meaning entities were correctly identified as no longer colliding and setPlayerInRangeOfButton was correctly changed to false).

```getEntityFromFixture```

Gets the two entities that collided and returns the entity that the player collided with if they did. Called in beginContact and endContact and tested alongside setPlayerInRangeOfButton observationally in game as described above.

```setPlayerInRangeOfButton```

Sets the player to be in range of the button via buttonComponent.setPlayerInRange(collider) so the ButtonComponent knows that there is currently a player colliding. Called in beginContact and endContact and tested alongside getEntityFromFixture observationally in game as described above.