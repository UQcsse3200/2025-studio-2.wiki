# Player Animations Test Plan

To fully test the PlayerAnimationController class, every method under the class needs to tested. This testing process uses Mockito to create mock objects such as a PlayerActions component and AnimationRenderComponent. This allows testing to occur in an enclosed and simplified environment. The aim is to verify when and what animations play.

## PlayerAnimationController Class
This class holds the logic for all player animations and when they are played. This includes animations for walking, stopping, jumping, dashing, crouching, idling and the player getting hurt. All animations are directional meaning they are dependent on the player's facing direction.

`create`
This method is purely an initialiser and holds the listeners for all other actions. This method's correctness can be ensured by testing all its subsidiary actions.

