# Player Animations Test Plan

To fully test the PlayerAnimationController class, every method under the class needs to tested. This testing process uses Mockito to create mock objects such as a PlayerActions component and AnimationRenderComponent. This allows testing to occur in an enclosed and simplified environment. The aim is to verify when and what animations play.

## PlayerAnimationController Class
This class holds the logic for all player animations and when they are played. This includes animations for walking, stopping, jumping, dashing, crouching, idling and the player getting hurt. All animations are directional meaning they are dependent on the player's facing direction.

`create`

This method is purely an initialiser and holds the listeners for all other actions. This method's correctness can be ensured by testing all its subsidiary actions.

`animateStop`

Tested in unit test `testAnimateStop` where the player is set to walk right. The animation for walking right is then checked to be started and then the player is set to stop walking. The player's idle animation is checked and should be started.

`animateJump`

Tested in unit tests `testAnimateJumpLeft` and `testAnimateJumpRight`. The player is set to walk in a specified direction. Then a jump action is triggered which should start the animation for jumping in that direction. A subsequent jump action is triggered which should produce the same results. This simulates a double jump. Then the player's landing is detected on which the player should begin to idle in that direction.

`animateWalk`

Tested in unit tests `testAnimateWalkLeft` and `testAnimateWalkRight`. The player is set to walk in a specified direction. The walking animation for that direction should subsequently play.

`animateCrouching`

Tested in unit tests `testAnimateCrouchingToIdle` and `testAnimateCrouchingToCrouch`. The first test first triggers a crouch event on the player which should result in a crouch animation. The player is then set to walk right which then plays the crouch move animation in that direction. The same is repeated for the left direction. A crouch event is triggered again in which the player uncrouches. This should return the player to the idle animation. The second test triggers three crouch events in order. After each triggering, the crouch animation should start, then return to idling, and then finally begin crouching again. This tests for the player's ability to toggle crouch animations seemlessly.

`setAnimation`


`animateDash`


`animateHurt`
