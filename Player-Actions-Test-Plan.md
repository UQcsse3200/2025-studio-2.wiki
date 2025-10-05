# Player Actions Test Plan
To fully test the PlayerActions class, every method under the class needs to be tested. To help with this several getter methods have been implemented to detect for relevant flags. Additional information such as vector directions may also be tested to ensure correctness.

## PlayerActions Class
This class holds the logic for the player's entire action scope. This includes walking, stopping, jumping, landing, sprinting, dashing, interacting, crouching and auxiliary functionality such as updating speed and momentum.

`create`

This method is purely an initialiser and holds the listeners for all other actions. This method's correctness can be ensured by testing all its subsidiary actions.

`update`

This method is constantly called at every frame of the game and updates player state. This method was premade and does not require further testing.

`updateSpeed`

This method is called by the other methods such as `update`, `stopWalking` and `crouch` to update the player's movement speed. Testing those functions will test the correctness of `updateSpeed`.

`walk`

Tested in unit test `testWalking` where the player is set to walk in a certain direction. The player's `moving` flag is checked to be true and their set X and Y directions are also checked.

`stopWalking`

Tested in unit test `testStopWalking` where the player is set to walk in a certain direction and then instructed to stop. Then the player's `moving` flag is checked to be false and their directions are checked to be 0, 0.

`jump`

Tested in unit test `testJump` where a jump event is triggered. During this the player's `isJumping` flag is checked to be true and the `isDoubleJump` flag should be false. Then a second jump event is triggered in which the `isJumping`and `isDoubleJump` are both checked to be true.

`onLand`

Tested in unit test `testOnLandResetsJump` where a jump event is triggered and then a landed event is triggered. The player's `isJumping`and `isDoubleJump` are both checked to be false.

`toggleAdrenaline`

Tested in unit tests `testPlayerAdrenaline` and `testAdrenalineCanBeToggled`. In this first test method, the player's adreline is activated and their adrenaline flag is checked to be true. In the second test method, the adrenaline mode is activated, deactivated and activated again, during which the `adrenaline` flag should be toggled from true to false back to true again.

`dash`

Tested in unit tests `testCanDash` and `testCantDashWhileCrouching`. The first test is a simple flag check on `hasDashed` to be true after a dash event is triggered. The second test ensures the player cannot dash while crouching by first activating crouch and then triggering a dash event. The `hasDashed` flag should be false. Then crouch is deactivated and a dash event is triggered again. Now the `hasDashed` flag should be true.

`attack`

This method was premade and is not currently being used and won't be tested.

`interact`

Tested in unit test `testInteractPlaysSound`. Since the usage of the interact feature is mainly implemented by Team 3 Puzzles, this unit test solely tests if the attached sound has been played. The interact event is triggered and the `soundPlayed` flag is checked to be true.

`onCollisionStart`

This method is a helper function for `onLand` and is therefore checked by testing `onLand`.

`crouch`

Tested in unit test `testCrouchTogglesState`. This test activated crouch, checks for the `crouching` flag to be true and then deactivated crouch and checks for the `crouching` flag to be false.

`glide` 

Tested in unit test `testGlideActivatesWhenAirborne`. This test double jumps the player, and activates glide. It checks for the isGliding flag to be true and then lands the player, where it then checks that the isGliding flag is false.

`jetpackOn` & `jetpackOff`

Tested in the unit test `testJetpackStopsWhenFuelReachesZero`. This test activates the jetpack with max fuel and checks the isJetpackOn flag is true. All fuel is then depleted for the player and the test checks for isJetpackOn to be false. 
