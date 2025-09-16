## What is Animated?
A number of animations have been created based upon the different actions a player can perform or an interaction with another entity. These being walking, jumping, crouching, dashing, taking damage, and idling. These are handled in the `PlayerAnimationController` class.

## How
These are activated by the `animator` using `animator.startAnimation(animationName)`.
This process is simplified by a single call to `private void setAnimation(String animationName)`. 
This method handles avoiding setting the animation if that is already the current animation, and updates the variable `currentAnimation` which tracks the animation being played.

Each animation has a seperate function like `animateDash` which plays the correct animation depending on the direction of the player (controlled by the `xDirection` variable) and each of these functions are triggered by the Events Listener. E.g. `entity.getEvents().addListener("jump", this::animateJump)`.

## Animation Assets
<img width="1024" height="256" alt="PLAYER" src="https://github.com/user-attachments/assets/83a522d3-63c7-4e59-baf6-de3508292c51" />

Credits to author AU_pixel
https://au-pixel.itch.io/robotbasepack

## PlayerAnimationController UML
<img width="492" height="694" alt="image" src="https://github.com/user-attachments/assets/32a33c75-fe9d-47ff-b1b5-d91fe0511589" />
