To achieve full coverage when testing the boxes, both the `BoxFactory` class and the `MoveableBoxComponent` and `AutonomousBoxComponent` classes needs to be tested.

## BoxFactory Class
The `BoxFactory` class contains no complex branching logic.  Coverage can be achieved by testing the three static factory methods: `createStaticBox`, `createMoveableBox` and `createAutonomousBox` by JUnit tests and observation.  Each method should return entities that contain the expected components, correct physics body type and correct rendering/scale.  

### createStaticBox()
**Observation**:  An instantiated static box will be rendered as a white square that is not affected by gravity and does not move when colliding with other objects.  <br>

**JUnit Tests**  
* The entity has a `TextureRenderComponent` with `"images/box_white.png"`
* The `PhysicsComponent` body type is `StaticBody`.
* The `ColliderComponent` is set to `PhysicsLayer.OBSTACLE`
* The scale is (0.5, 0.5)

### createMoveableBox()
**Observation**: An instantiated moveable box will be rendered as a blue square and respond to player pushing/lifting.<br>

**JUnit Tests**
* The entity has a `TextureRenderComponent` with `"images/box_blue.png"`
* The `PhysicsComponent` body type is `DynamicBody`.
* The `ColliderComponent` is set to `PhysicsLayer.OBSTACLE`
* The `ColliderComponent` properties are:  density 1f, restitution 0.1f, friction 0.8f
* The entity has a `MoveableBoxComponent`.
* The scale is (0.5, 0.5)


### createAutonomousBox()
**Observation**: An instantiated autonomous box will be rendered as an orange square and moves between the specified left and right boundaries.

**JUnit Tests**
* The entity has a `TextureRenderComponent` with `"images/box_orange.png"`.
* The `PhysicsComponent` body type is `KinematicBody`.
* The `ColliderComponent` is set to `PhysicsLayer.OBSTACLE`.
* The entity has an `AutonomousBoxComponent`.
* That the `AutonomousBoxComponent` is initialized with the given bounds (leftX, rightX) and speed.
* The scale is (0.5, 0.5).

