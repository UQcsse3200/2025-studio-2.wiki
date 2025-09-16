# Overview
The player can pick up utility as they traverse the game's environments. These are known as upgrades and increase the player's action scope by allowing them to perform new abilities. This page is dedicated to upgrades that enhance player movement.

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

