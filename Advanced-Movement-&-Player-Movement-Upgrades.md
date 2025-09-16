# Overview
The aim of advanced movement is to increase the user's array of possible input thus enhancing gameplay experience by streamlining the movement experience especially for a puzzle platformer.

## Double Jump
Double jump is an additional vertical boost to the regular jump that allows the player to achieve a higher height by jumping (pressing 'space') again middair. The addition of an extra jump requires the detection of when the player lands on the ground to indicate when the player can jump again. This was implemented by creating a collision box but only for the player's foot so when the player lands the `isJumping` and `isDoubleJump` flags are reset. The player can only jump when these flags are false.

```
void onCollisionStart(Fixture selfFixture, Fixture otherFixture) {

    if ("foot".equals(selfFixture.getUserData())) {
      onLand();
    }
  }

void onLand() {
    Body body = physicsComponent.getBody();
    isJumping = false;
    isDoubleJump = false;

  }
```
## Dash - Player Upgrade
The dash is a horizontal movement boost that allows the player to cover a short distance very quickly. It is activated by pressing the "LEFT SHIFT" while moving horizontally (and not crouching) by which the player is propelled forwards in the direction they were travelling in. Dashing is implemented with a horizontal impulse like so:
```
void dash(Vector2 direction) {

    if (crouching) {
      return;
    }

    this.walkDirection = direction;
    moving = true;

    Body body = physicsComponent.getBody();

    direction.scl(DASH_SPEED_MULTIPLIER);
    body.applyLinearImpulse(direction, body.getWorldCenter(), true);
    direction.scl((float) 1 / DASH_SPEED_MULTIPLIER);
  }
```

## Sprint
Sprinting is a toggleable speed boost to the player's walking speed activated by pressing 'V'. It can be activated both when the player is stationary or moving but cannot be activated during crouching. It works by multiplying the player's base walk speed by a factor of tree.
```
private static final Vector2 ADRENALINE_SPEED = WALK_SPEED.cpy().scl(3);
```
It's toggleable nature is implemented by switching between the two states of a boolean flag `adrenaline`.
```
void toggleAdrenaline(Vector2 direction) {
    if (crouching) {
      return;
    }
    this.walkDirection = direction;
    adrenaline = !adrenaline;
  }
```
This flag will be discussed alongside the crouching flag further below with regards to how the player's movement speed is updated.

## Crouch
Crouching is a toggleable state that the player can switch between by pressing 'C'. The crouching state slows the player but reduces their collision hitbox size (height reduced only) so that they can fit into otherwise too tight gaps. It can be activated at anytime whether the player is stationary or moving and works by reducing the player's base walk speed by 70%. Crouching disables sprinting and dashing.
```
private static final Vector2 CROUCH_SPEED = WALK_SPEED.cpy().scl(0.3F);
```
The crouch state is tracked by the `crouching` flag and speed is updated accordingly.
```
void crouch() {
    StandingColliderComponent standing = entity.getComponent(StandingColliderComponent.class);
    CrouchingColliderComponent crouch =
            entity.getComponent(CrouchingColliderComponent.class);
    if (crouching) {
      crouching = false;
      standing.getFixtureRef().setSensor(false);
      crouch.getFixtureRef().setSensor(true);
    } else {
      crouching = true;
      standing.getFixtureRef().setSensor(true);
      crouch.getFixtureRef().setSensor(false);
    }
    updateSpeed();
  }
```

## Glide - Player Upgrade

Gliding is a holdable state that the player can activate by pressing and holding the left ctrl key by default while airborne and is disabled by releasing left ctrl key. The player must have used their first jump to be able to achieve a glide. This ability reduces the players downwards falling speed by scaling their gravity down to 10% of the original gravity, extending airtime. 

`body.setGravityScale(0.1f);`

The jumping flag is used to track the glide state, as well as a check to ensure the player has minimal upwards momentum when activating the glide to ensure jump height remains unaffected. 

Glide takes a boolean to track if the glide should be activated. This bool is received from an event listener which is triggered by the pressing and release of left ctrl key.
---java
private void glide(boolean on) {
    Body body = physicsComponent.getBody();
    boolean isOutOfJumps = (isJumping) && (isDoubleJump);

    if (on && isOutOfJumps) {
      if (body.getLinearVelocity().y < 0.5f) {
        body.setGravityScale(0.1f);
      }
    } else {
      body.setGravityScale(1f);
    }
  }
---


## Jetpack - Player Upgrade 
The jetpack is a holdable ability that the player can activate by holding down the 'W' key when the jetpack is acquired by the player. It is disabled by releasing the 'W' key. 

While active, the jetpack provides continuous upwards movement, allowing for limited flight. The jetpack currently holds a max of 100 fuel, and is disabled once the players fuel reaches zero. 

`private static final int FUEL_CAPACITY = 100;`

`private int jetpackFuel = FUEL_CAPACITY;`

Jetpack fuel is then regenerated once the player releases the 'W' key. The jetpack state is tracked by the isJetpackOn flag, and the jetpackFuel variable manages the available fuel for the player. The jetpack activation is controlled by boolean events triggered when the 'W' key is pressed or released. 

```java
private void jetpackOn() {
    isJetpackOn = true;
    isJumping = true;
    jetpackSound.loop();
  }

private void jetpackOff() {
    isJetpackOn = false;
    jetpackSound.pause();
  }
```
The upwards movement of the jetpack is handled in the update function, and the update speed function. 
```java
In updateSpeed()
if (entity.getComponent(KeyboardPlayerInputComponent.class).getIsCheatsOn()) {
      float deltaVy = desiredVelocity.y - velocity.y;
      float maxDeltaVy = MAX_ACCELERATION /*inAirControl*/ * Gdx.graphics.getDeltaTime();
      if (deltaVy > maxDeltaVy) deltaVy = maxDeltaVy;
      if (deltaVy < -maxDeltaVy) deltaVy = -maxDeltaVy;
      impulseY = deltaVy * body.getMass();

    } else if (isJetpackOn) { //Here jetpack upwards impulse is calculated

      impulseY = 1.1f * 1.2f * body.getMass();
    } else {
        impulseY = 0f;
    }

    Vector2 impulse = new Vector2(deltaV * body.getMass(), impulseY);
    body.applyLinearImpulse(impulse, body.getWorldCenter(), true);

In update()
if (moving || isJetpackOn) {
      updateSpeed();
    }

    if (jetpackFuel <= 0) {
      jetpackOff();
    }

    if (isJetpackOn) {
      jetpackFuel--;
      body.setGravityScale(0f); //for impulse to act upwards
    } else if (jetpackFuel < FUEL_CAPACITY) {
      jetpackFuel++;
    }

    if (!isJetpackOn) {
      body.setGravityScale(1f);
    }
```

## Updating Player Speed
The updateSpeed method under the PlayerActions class is called when player's currentmovement speed needs to be changed. Changes occur based on tracking flags such as `adrenaline` and `crouching` which are updated by their respective methods.
```
private void updateSpeed() {
    Body body = physicsComponent.getBody();
    Vector2 velocity = body.getLinearVelocity();
    Vector2 desiredVelocity;

    if (adrenaline) {
      desiredVelocity = walkDirection.cpy().scl(ADRENALINE_SPEED);
    } else if (crouching) {
      desiredVelocity = walkDirection.cpy().scl(CROUCH_SPEED);
    } else {
      desiredVelocity = walkDirection.cpy().scl(WALK_SPEED);
    }
  }
```

## Acceleration and In-Air Control
To emulate the true platformer feel, the player should not instantly snap to the set walking speed when a horizontal movement input is made. The player's velocity should gradually accelerate to the desired speed and when stopping, it should also slightly deccelerate creating that slight sliding effect in many platform games. Additionally, player's should have less horizontal control while in the air. This is also common in platformer games. In the air, the player's max horizontal acceleration is reduced by 80% meaning left/right input nudges the player a lot less than if they were on the ground.

```
    float inAirControl = isJumping ? 0.2f : 1f;

    float deltaV = desiredVelocity.x - velocity.x;
    float maxDeltaV = MAX_ACCELERATION * inAirControl * Gdx.graphics.getDeltaTime();
    if (deltaV > maxDeltaV) deltaV = maxDeltaV;
    if (deltaV < -maxDeltaV) deltaV = -maxDeltaV;

    Vector2 impulse = new Vector2(deltaV * body.getMass(), 0);
    body.applyLinearImpulse(impulse, body.getWorldCenter(), true);
```

## PlayerActions Class UML Diagram
<img width="943" height="873" alt="image" src="https://github.com/user-attachments/assets/92150bed-afce-40ab-bea2-d5f0c0c67920" />
