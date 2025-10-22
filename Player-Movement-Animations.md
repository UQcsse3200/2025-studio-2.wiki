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

## Newly Updated Animation Assets
<img width="1024" height="256" alt="PLAYER" src="https://github.com/user-attachments/assets/173d7d5b-9f06-422d-9f93-b8564a73ba38" />

Credits to author craftpix.net
https://free-game-assets.itch.io/11-free-pixel-art-explosion-sprites?download#google_vignette

## PlayerAnimationController UML
<img width="492" height="694" alt="image" src="https://github.com/user-attachments/assets/32a33c75-fe9d-47ff-b1b5-d91fe0511589" />

## Animation Sequence Diagrams
### Regular
<img width="864" height="292" alt="Screenshot 2025-09-18 at 9 32 46 am" src="https://github.com/user-attachments/assets/0803eb81-248a-4c75-89ea-13bd268de501" />

### Crouch
<img width="875" height="340" alt="Screenshot 2025-09-18 at 9 36 33 am" src="https://github.com/user-attachments/assets/df4aeefb-062e-44c5-bd8e-231c1b71dc7c" />

### Dash/Jump/Hurt
<img width="880" height="308" alt="Screenshot 2025-09-18 at 9 41 22 am" src="https://github.com/user-attachments/assets/508d7885-7cb2-4af2-8b1c-afd920ef55b7" />

### Revert Animation (Called after Dash/Jump/Hurt)
<img width="1439" height="381" alt="Screenshot 2025-10-20 at 9 06 54 pm" src="https://github.com/user-attachments/assets/dde849ab-e257-4991-9707-de1a37b68a20" />

