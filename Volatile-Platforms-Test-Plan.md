# Volatile Platforms Test Plan
To fully test the volatile platform logic, the VolatilePlatformComponent class and the PlatformFactory class must be verified to ensure correct spawning, collision handling, disappearance, and respawn functionality of regular volatile platforms and pressure plate linked volatile platforms. Internal behaviour is validated through both automated unit tests and visual observation of the game to confirm expected timing, animations and event triggers.

## VolatilePlatformComponent class
This class contains the core logic for volatile platforms. It manages timers, disappearance, reappearance, visibility, collision enabling, and integration with pressure plates. Below is each method in the class and how it is tested through unit tests and visual observations.

```create```
* volatilePlatform_initiallyVisible() verifies that upon creation volatile platforms are visible with the correct texture and have active colliders so that the player can stand on them. Tested visually through observing creation in game and the above behaviour occurring

* volatilePlatform_hasAllComponents() confirms all required subcomponents (ColliderComponent, TextureRenderComponent, VolatilePlatformComponent) exist and are initialised correctly

Creation was visually verified through observationin game that upon creation regular volatile platforms appear visible and are able to be jumped on, and linked plate platforms appear invisible and cannot be collided with.

```update```
* update_respawnsPlatformAfterDelay() confirms that after the platform disappears, it correctly reappears after the specified respawn delay, restoring visibility and collider state
* linkedPlatform_updateDoesNotChangeVisibilityWithoutPlate() ensures that when linked to a pressure plate the update loop does not incorrectly alter visibility unless triggered by plate events

Both types of platforms were observed working in game with regular platforms disappearing after collision and then reappearing, and linked plates becoming visible and able to be collided with after the linked pressure plate was pressed.

```onCollisionStart```
* update_respawnsPlatformAfterDelay() indirectly tests onCollisionStart by ensuring that disappearance timing and subsequent respawn occur correctly once triggered by collision. Also confirmed by observation that volatile platforms only disappear after collision with a player and that nothing happens when a player collides with a plate linked platform (as these are triggered by the pressure plate and not the player collision).

```disappear```
* setVisible_showsAndHidesPlatform() indirectly verifies by checking the texture and collider toggling logic which are changed through the disappear method
* update_respawnsPlatformAfterDelay() also indirectly verifies the disappear method by ensuring the correct state change before respawn, as again the disappear is what makes the platforms state change before they can be respawned.

Disappear was mainly tested through visual observation of the volatile platforms and confirming that the texture and collider completely disappear after player collision, and that plate linked platforms correctly disappear after the pressure plate is released

```respawn```
* update_respawnsPlatformAfterDelay() confirms that after the respawn delay the texture and collider return to their active state. Tested visually also by confirming in game that volatile platforms reappear after they have disappeared and that plate linked platforms appear when the pressure plate is pressed by the player or a box

```linkToPlate```
* linkToPlate_triggersVisibility() confirms that pressing and releasing the plate triggers the correct texture updates and collider changes
* linkedPlatform_initiallyHidden() verifies that a linked platform starts hidden as the pressure plate starts unpressed
* linkedPlatform_respondsToPlateEvents() confirms that visibility changes correctly following press and release events, i.e. thae pressure plate being pressed and then released

Linked plate platforms were thoroughly visually tested by pressing and releasing the pressure plate and observing the platform correctly appear and disappear as expected, as well as the collider being created and destroyed as expected.

```onPlatePressed```
* linkedPlatform_respondsToPlateEvents() confirms the platform correctly updates texture to visible and collider to on when plate is pressed. Visually tested as stated above in linkToPlate


```onPlateReleased```
* linkedPlatform_respondsToPlateEvents() confirms the platform correctly updates texture to hidden and collider to off when plate is released. Visually tested as stated above in linkToPlate


```setVisible```
* setVisible_showsAndHidesPlatform() confirms that visibility updates both the texture (visible and hidden) and collider sensor state correctly for visible and hidden modes. Observed by turning on visual colliders and confirming both normal volatile platforms and plate linked platforms have collider when visible and collider is destroyed when they are hidden.


## PlatformFactory class
The PlatformFactory class is responsible for the creation of all platforms, but here we will focus on just the ones related to Volatile Platforms (i.e. volatile platforms and pressure plate linked platforms) as that is the focus of this test plan.


```createVolatilePlatform```
* createVolatilePlatform_hasAllComponents() ensures the entity has all required components:
    * TextureRenderComponent
    * PhysicsComponent
    * ColliderComponent
    * VolatilePlatformComponent
    * AnimationRenderComponent

* createVolatilePlatform_isStatic() confirms the PhysicsComponent is a static body so it can be interacted with
* createVolatilePlatform_isOnObstacleLayer() checks that the collider is assigned to PhysicsLayer.OBSTACLE so it renders correctly and interacts with the expected entities

These tests collectively ensure that volatile platforms are created correctly ready to interact with the player and respond to their lifetime and respawn logic as expected. The creation was also tested by observing platforms after creating them in a level and confirming it interacts with all entities and player as expected.

```createPressurePlatePlatform```
* createPressurePlatePlatform_hasAllComponents() verifies the entity has all required components:
    * TextureRenderComponent
    * PhysicsComponent
    * ColliderComponent
    * VolatilePlatformComponent

* createPressurePlatePlatform_isOnObstacleLayer() confirms the collider is assigned to PhysicsLayer.OBSTACLE so it renders correctly and interacts with the expected entities
* createPressurePlatePlatform_isStatic() ensures the PhysicsComponent is a static body so it can be interacted with

These tests validate that pressure plate linked platforms are created correctly with the necessary components and collision setup, allowing them to interact with linked pressure plates in the game. Like regular volatile platforms this was tested by visual observation in game after creation, and confirming pressure plate linked plates interact with all other entities and player as expected.