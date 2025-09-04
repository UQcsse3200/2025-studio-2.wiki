# Overview

## Horizontal Movement (Walking)
The player primarily traverses the world horizontally by holding down the 'A' and 'D' keys to move left and right respectively. When only holding down 'A' or 'D' the player travels at its base speed (or walking speed) which is set by a vector.
```
private static final Vector2 WALK_SPEED = new Vector2(7f, 7f); // Metres
```

Walking is implemented through the walk method in the PlayerActions class which takes a horizontal direction and sets the player's walk direction to it. Additionally it sets a 'moving' flag to true which is used for tracking purposes.
```
void walk(Vector2 direction) {
    this.walkDirection.x = direction.x;
    moving = true;
  }
```

When the user releases a movement key the character stops which is implemented by assigning `this.walkDirection` to a zero vector (`Vector2.Zero.cpy()`) and updating player speed. The 'moving' flag is also set to false.

```
void stopWalking() {
    this.walkDirection = Vector2.Zero.cpy();
    updateSpeed();
    moving = false;
  }
```

## Vertical Movement (Jumping and Falling)
### Jumping
The game environment (being a puzzle platformer) features gravity and so the player traverses the world vertically by jumping and falling. Jumping is triggered by the 'SPACE' key and is coded as a vertical impulse which is a value scaling with the player's mass.

```
void jump() {

    if (isJumping && isDoubleJump) return;
    if(isJumping) isDoubleJump = true;
    Body body = physicsComponent.getBody();
    Vector2 vel = body.getLinearVelocity();

    if (vel.y != 0) {
      body.setLinearVelocity(vel.x, 0f);
    }

      float impulseY = body.getMass() * JUMP_IMPULSE_FACTOR;
      body.applyLinearImpulse(new Vector2(0f, impulseY), body.getWorldCenter(), true);
      isJumping = true;
  }
```

### Falling
Falling allows the player to move downwards and is implemented by setting game gravity in the PhysicsEngine class:
```
private static final Vector2 GRAVITY = new Vector2(0f, -40f);
```

## Player Actions Class UML Diagram
<img width="853" height="800" alt="PlayerActions_Class_UML_Sprint_1_1_optimized" src="https://github.com/user-attachments/assets/e888cde0-62d2-4c3b-bdfa-3868ba5ec1cc" />

