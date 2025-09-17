# Buttons Test Plan
To test the button components, the ButtonComponent class, **the ButtonManagerComponent** class and the ButtonFactory class need to be tested to ensure full coverage. The related ObjectContactListener that detects collisions with the player also needs to be tested to ensure that interactions between the player and button occur as expected.

## ButtonComponent Class

This class mainly contains internal logic of the button entity and is therefore mainly tested through unit tests in the codebase. The combination of all the methods in this class was tested by visually observing the game in progress and confirming that when the player was collided with the button and E was pressed, the expected behaviour of the button visually pushing in and out happened, and other events triggered.

```create```

This method is empty and doesn't require testing

```update``` **(new - previously empty)**

Tested in the unit test update_autoUnpressAfterTimeExpires() by verifying that timed buttons unpress automatically after 16 seconds (timed buttons press for 15 seconds). This time behaviour is validated by mocking GameTime after a button is pressed. This method is also tested indirectly in all ButtonManagerComponent unit tests as they rely on this update logic to set and check the time left after a button assigned to a manager is pushed. Visually tested by observing button returning to unpressed state after 15 seconds.

```setPlayerInRange```

Tested in unit tests setPlayerInRange_setsPlayerCorrectly() and setPlayerInRange_nullColliderResetsState() by verifying the internal state is updated. For playerInRange it checks that true or false is set correctly depending if player is in range and checks that playerCollider is reset when playerInRange is null. In playerInteract_togglesButton() it also checks that an event listener is added to players "interact" event when a player is set in range. Tested also via observation in game that the player could not interact with the button while not collided with it, and could when they were.

```onPlayerInteract```

This method is tested in playerInteract_togglesButton() and playerInteract_doesNotToggleIfRight() by simulating the "interact" event and checking that the button state does toggle and that this doesn't happen when the player is to the right of the button. These tests are confirmed with the isPushed() method that returns the buttons state. Observing the game in progress it was also checked that when the button was interacted with, this could only be done from the left and it triggered the interact event causing either platforms to move and keys to spawn.

```toggleButton``` **(updated)**

Tested in same methods as above (playerInteract_togglesButton() and playerInteract_doesNotToggleIfRight()) and verifies that when interacted with, isPushed variable changes and the TextureRenderComponent is updated (done by mocking the renderer). The TextureRenderComponent being updated is also tested in toggleButton_updatesPlatformButtonTexture(), toggleButton_updatesDoorButtonTexture() and toggleButton_updatesStandardButtonTexture(), to check that it is correctly updated for each type of button's texture. Observed the same as above by interacting with the button and ensuring that the visual entity changed between the pushed and unpushed images and renders correctly. 

Timed puzzle buttons are tested in toggleButton_callsPuzzleManager_onButtonPressed() to ensure when a timed button attached to a manager is toggled, the puzzle manager in ButtonManagerComponent is notified to the toggle. toggleButton_doesNotImmmediatelyUnpress_whenPuzzleIncomplete() tests that when a button that is attached to a manager is toggled, it stays pressed until puzzle timer runs out. This is also visually observed in game by ensuring buttons unpress together when puzzle isn't completed.

```setType```

This method is called in ButtonFactory.createButton() and confirmed via observing that the buttons are created with the correct images when a type is set (i.e. they are the correct colour associated with the type as expected). As there are no other internal differences in button types the colour is the only part that needs to be teested to confirm this method works as expected.

```setPushed```

Was created to use in testing to confirm other methods correctly change the isPushed variable. Tested in setPushed_setsState(), to confirm it correctly sets the isPushed variable.

```isPlayerInRange```

Was created to use in testing to confirm other methods correctly change the playerInRange variable. Verified as part of setPlayerInRange_setsPlayerCorrectly() and setPlayerInRange_nullColliderResetsState() to confirm it returns the correct information of whether or not player in range.

```getPlayerCollider```

Was created to use in testing to confirm other methods correctly change the playerCollider variable. Verified as part of setPlayerInRange_setsPlayerCorrectly() and setPlayerInRange_nullColliderResetsState() to confirm it returns or resets the correct player collider. 

```isPushed```

Is used in assert claims to check whether buttons are correctly set to pushed or unpushed based on things such as timer in puzzle buttons, and if player has interacted

```forceUnpress``` **(new)**

This method is tested in forceUnpress_unpressesButton() and forceUnpress_whenNotPushed_doesNothing() to check that when called a button is force unpressed it is visually changed to unpressed and the state is changed also. This also ensures when the method is called on an already pushed button, nothing occurs. These tests allow this method to be used in testing in ButtonManagerComponent to test timed buttons implementation and buttons changing on puzzle completion/failure. Verified through visual observation of all timed buttons unpressing when a puzzle isn't completed and no reward spawning.

```setDirection``` **(new)**

This method is unit tested in setDirection_setsValidAndInvalidValues() to ensure that it accepts direction inputs without causing errors. The actual visual rotation of the buttons is tested by visually observing the game and ensuring that each direction can only be pressed from the expected side.


## ButtonFactory Class
This class contains the creation logic for the button and the puzzle button and was tested via unit tests that check all components are added correctly, and by visually observing that the buttons are created as expected on the game screen.

```createButton``` **(updated)**

This method is tested using multiple unit tests to verify the button entity is configured correctly depending on the input parameter. The tests:
- test all components (TextureRender, Physics, Collider, Button) are present
- test for different button types ("platform", "door" and standard) and pressed/unpressed states
- test that the PhysicsComponent uses a static body type
- test that the ColliderComponent is assigned to the OBSTACLE physics layer
- test all rotation options (up, left, down, right) all render correctly
- test scale is set correctly

```createPuzzleButton``` **(new)**

This method is tested the same as above to ensure all parameters work the exact same as regular buttons. Additionally it is tested with createPuzzleButton_registersToManager() to ensure that puzzle buttons are registered to the correct ButtonComponentManager when created. Tested also by visually observing the puzzle buttons are created the same and have all the same components as normal buttons

This ensures all components are correctly added and initialised. Also tested visually by observing that button creation in game works and that the button does not allow the player to walk through it.

## ButtonManagerComponent class **(all new)**
The ButtonComponentManager is used to assign buttons that should be apart of the same puzzle to the same manager. This manager keeps track of button states and puzzle completion. To test this class unit tests were written to ensure coverage of the code, and it was visually observed to ensure in practice all logic works as expected.

```addButton```

Tested with addButton_addsCorrectly() to ensure when a button is added to a manager it is correctly added to the managers list by checking that the list contains the correct button instance, and only that.

```onButtonPressed```

Method tested with unit test onButtonPressed_startsTimer() to check that when one of the buttons that is added to a manager is pressed, the timer begins and it decreases after an update. Visually observed by printing the time left to the console and seeing the timer begin and decrease after a button press.

```update```

The update method manages the puzzle active state, decreases the timer if it has been started, checks the button in the managers pushed/unpushed state and checks puzzle completion or failure every update. To test this update_allButtonsPressed_triggersPuzzleCompleted() and update_notAllPressed_timerExpires_unpressesAll() unit tests check that if all buttons are pressed within timer, the puzzle state is changed to completed and event triggered, and if not it is not completed. It checks that if not completed, the buttons are force unpressed (with forceUnpress that has previously been tested). This was visually observed the same as above, by checking that buttons unpress if not completed in time, and by checking that expected thing spawns if completed (i.e. completion event correctly triggered).

```isPuzzleCompleted```

Unit test isPuzzleCompleted_returnsFalseInitially() and isPuzzleCompleted_returnsTrueAfterSuccess() test that this method correctly begins with the puzzle not completed when a puzzle is begun, and checking that variable puzzleCompleted is set to true when all the buttons are pushed within the designated time frame.

```resetPuzzle```

resetPuzzle_resetsAllButtonsAndTimer() unit test tests that this method correctly resets the timer to 0 and that all buttons are force unpressed when the puzzle is reset. Visually observed as mentioned in methods above. The visual observation also confirms that other buttons that are not added to the manager are not reset to unpushed state when the buttons in the manager are.

```getTimeLeft```

The unit test getTimeLeft_returnsZeroIfInactive() confirms the behaviour of the timer that it should always remain at 0 when the puzzle is not in progress. onButtonPressed_startsTimer() indirectly tests this method by ensuring that after the puzzle has begun, the timer has gone below 15 seconds, meaning it is counting down as intended. This method was created for the future implementation of displaying the timer on the screen, so is not currently in use in the game. Despite this it was used to print the puzzle timer to the terminal and checked that it displays the correct time and counts down correctly during the puzzle, so that in future it can be implemented easily.

```getButtons```

This method was added for testing purposes to test other methods correctly alter the state of the manager, and is indirectly tested in addButton_addsCorrectly() to confirm the adding of a button to a manager works.



This class was also heavily visually tested through gameplay and checking that the correct things were spawned upon puzzle completion, as well as checking that all buttons that are a part of a manager unpress simultaneously on puzzle failure (confirming that they are all part of the same manager and the manager works as expected).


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