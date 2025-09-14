To achieve full coverage when testing the boxes, both the `BoxFactory` class and the `MoveableBoxComponent` and `AutonomousBoxComponent` classes needs to be tested.

## BoxFactory Class
Coverage of the `BoxFactory` class can be achieved by testing the three static factory methods: `createStaticBox`, `createMoveableBox` and the bulider AutonomousBoxBuilder.  Each method should return entities that contain the expected components, correct physics body type and correct rendering.  

### createStaticBox()
Verified via Junit testing that a created static box contains: TextureRenderComponent, PhysicsComponent with StaticBody type and ColliderComponent. 
An instantiated static box will be rendered as a white square that is not affected by gravity and does not move when colliding with other objects.  
Scale (0.5, 0.5) and collider properties are currently hardcoded and subject to change as game levels are built.<br>

### createMoveableBox()
Verified via Junit testing that a moveable box will be rendered as a blue square and respond to player pushing/lifting.<br>
Observed that the entity has a `TextureRenderComponent` with `"images/box_blue.png"` and that the `PhysicsComponent` body type is `DynamicBody`.  
Future upgrade: Add Junit tests for `MoveableBoxComponent` and for collider physical properties (density, restriction, friction) which are currently hardcoded.

### createAutonomousBox()
Verified via Junit testing that an autonomous box contains `TextureRenderComponent` (or `AnimatedRenderComponent` when using `.atlas`), `PhysicsComponent` with `KinematicBody` type, `ColliderComponent`, `HitboxComponent`, `CombatStatsComponent` (with correct damage), `TouchAttackComponent` (with correct knockback), `AutonomousBoxComponent` (with correct movement bounds and speed).<br>

Verified that the builder supports `moveX` / `moveY` bounds, custom `speed` values, scale settings, tooltip text and style, correct midpoint spawn coordinates, and custom textures. <br>

## MoveableBoxComponent Class
This component handles interactions (currently proximity, lifting, carrying and dropping) between the player and a moveable (blue) box entity.  The tests focus on observing state changes in the component, verifying event handling and confirming correct updates to the physics body.

### create()
Observed that when a component is created, it correctly retrieves and stores the PhysicsComponent of the box entity.

### setPlayerInRange()
Observed that when a valid `ColliderComponent` is provided, the moveable box component updates its state to confirm a player is in range.

### onPlayerInteract()
Observed that when a player is within lift range of a moveable box, the `interact` event is triggered and the `isLifted` flag is toggled.

### toggleLift()
Observed that when lifting, the `interact` event is triggered.

### update()
Observed that when the box is lifted, the box's position is changed.

### onPlayerWalk()
Observed that when the player walks, the box moves with the player.

### resetPlayerState()
Observed that when this method is called, the player is no longer in range, the collider is cleared and the box is not lifted.  
 
## AutonomousBoxComponent()
This component moves a box autonomously between two boundary points.  The box can be set to move horizontal, vertically or diagonally.  The speed of the box movement can also be set.  The tests focus on confirming the conponent is initialised correctly, stores the attributes, updates the box's physics and handles animation flipping.

### create()
Observed that the component retrieves and stores a reference to the box's `PhysicsComponent`.  Ensures movement bounds and speed can be set correctly.

### update()
Observed that calling this method moves the box according to its speed, direction and delta time. It reverses direction at left/right or top/bottom bounds, and updates the physics body.  Observed that the component flips the AnimationRenderComponent horizontally based on the current horizontal movement direction. 