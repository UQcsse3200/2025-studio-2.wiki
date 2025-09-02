To achieve full coverage when testing the boxes, both the `BoxFactory` class and the `MoveableBoxComponent` and `AutonomousBoxComponent` classes needs to be tested.

## BoxFactory Class
Coverage of the `BoxFactory` class can be achieved by testing the three static factory methods: `createStaticBox`, `createMoveableBox` and `createAutonomousBox` by JUnit tests and observing those objects in the game.  Each method should return entities that contain the expected components, correct physics body type and correct rendering.  

JUnit tests to check for the presence of the TextureRenderComponent, PhysicsComponent and ColliderComponent, and to check for the correct body type, have already been implemented.  JUnit tests for the other attributes mentioned for each box were not implemented, as those values are currently hard-coded.  If their implementation changes to injecting these values via the constructor parameters, then JUnit tests should be expanded to cover all attributes. 

### createStaticBox()
An instantiated static box will be rendered as a white square that is not affected by gravity and does not move when colliding with other objects.  <br>

Observed that the entity has a `TextureRenderComponent` with `"images/box_white.png"` and that the `PhysicsComponent` body type is `StaticBody`.

Not yet tested is whether the `ColliderComponent` is set to `PhysicsLayer.OBSTACLE` and the scale is (0.5, 0.5), as these values are hardcoded and are also subject to change as the game levels are built.

### createMoveableBox()
An instantiated moveable box will be rendered as a blue square and respond to player pushing/lifting.<br>

Observed that the entity has a `TextureRenderComponent` with `"images/box_blue.png"` and that the `PhysicsComponent` body type is `DynamicBody`.  

Not yet observed is whether the `ColliderComponent` is set to `PhysicsLayer.OBSTACLE` and that its properties are:  density 1f, restitution 0.1f, friction 0.8f, and whether the entity has a `MoveableBoxComponent` and whether the scale is (0.5, 0.5).  These values are currently hardcoded and are subject to change several times as this object is placed in new game levels and changes to gravity affect this box's movement.

### createAutonomousBox()
An instantiated autonomous box will be rendered as an orange square and moves between the specified left and right boundaries.<br>

Observed that the entity has a `TextureRenderComponent` with `"images/box_orange.png"` and that the `PhysicsComponent` body type is `KinematicBody`. 
 
Not yet observed is whether the `ColliderComponent` is set to `PhysicsLayer.OBSTACLE`, whether it has an `AutonomousBoxComponent`, whether it is initialised with the leftX and rightX bounds and speed, and whether its scale is (0.5, 0.5).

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
This component moves a box autonomously between two boundary points.  The box can be set to move horizontal or vertical.  The speed of the box movement can also be set.  The tests focus on confirming the conponent is initialised correctly, stores the attributes and updates the box's physics.

### create()
Observed that the component retrieves and stores a reference to the box's `PhysicsComponent`.  

### update()
Observed that calling this method moves the box horizontally based on the speed and delta time. 
It is not yet observed that when the box reaches either the left or right position, its direction flips.
