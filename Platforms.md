#### Overview
Platforms provide surfaces for traversal and puzzle flow:
- Moving platforms for timed traversal.
- Button-triggered platforms for gated movement.
- Static platforms for stable terrain and boundaries.

#### Files
- core/src/main/java/com/csse3200/game/entities/factories/PlatformFactory.java
- core/src/main/java/com/csse3200/game/components/platforms/MovingPlatformComponent.java
- core/src/main/java/com/csse3200/game/components/platforms/ButtonTriggeredPlatformComponent.java

---

#### Static platforms

- **Purpose:** Immovable ground/walls used as level geometry.
- **Factory:** 
  - PlatformFactory.createStaticPlatform()
- **Physics:**
  - Body type: StaticBody
  - Collider layer: PhysicsLayer.OBSTACLE
- **Rendering:**
  - Texture: images/platform.png
  - TextureRenderComponent.scaleEntity() called to size the sprite to the physics shape.

Example usage:
```java
var platform = PlatformFactory.createStaticPlatform();
// spawn in your GameArea at desired position
```

---

#### Moving platforms

- **Purpose:** Moves between a start and a target by a fixed offset at a fixed speed, reversing at the ends.
- **Factory:**
  - PlatformFactory.createMovingPlatform(Vector2 offsetWorld, float speed)
- **Component:** MovingPlatformComponent
  - **Key fields:** 
    - offset (relative world movement from spawn)
    - speed (units per second)
    - epsilon (snap threshold)
  - **create():**
    - Reads start from entity.getPosition()
    - Computes end = start + offset
  - **update():**
    - Computes dir = target − current position
    - If within epsilon:
      - body.setTransform(target, angle)
      - setLinearVelocity(0,0)
      - forward = !forward
    - Else:
      - setLinearVelocity(normalized(dir) * speed)
- **Physics:**
  - Body type: KinematicBody
  - Collider: OBSTACLE, friction set to 7f in factory
- **Rendering:**
  - Texture: images/platform.png, scaled to body

Example usage:
```java
var platform = PlatformFactory.createMovingPlatform(new Vector2(5f, 0f), 2f);
// spawn in your GameArea at desired position
```

---

#### Button-triggered platforms

- **Purpose:** Stays still until toggled by an in-world button, then moves between origin and origin + offset.
- **Factory:**
  - PlatformFactory.createButtonTriggeredPlatform(Vector2 offsetWorld, float speed)
- **Component:** ButtonTriggeredPlatformComponent
  - **Key fields:**
    - offset, speed, epsilon
    - origin (from physics body position at create)
    - enabled (toggled by event), forward (movement direction)
  - **create():**
    - physics = entity.getComponent(PhysicsComponent)
    - origin = physics.getBody().getPosition()
    - listens for "activatePlatform" → toggles enabled
  - **update():**
    - If not enabled: return
    - target = forward ? origin + offset : origin
    - If within epsilon:
      - body.setTransform(target, angle)
      - setLinearVelocity(0,0)
      - active = false
      - (optional enhancement: forward = !forward to allow back-and-forth)
    - Else:
      - setLinearVelocity(normalized(dir) * speed)
- **Physics:**
  - Body type: KinematicBody
  - Collider: OBSTACLE
- **Rendering:**
  - Texture: images/platform.png

Example usage:
```java
var platform = PlatformFactory.createButtonTriggeredPlatform(new Vector2(0f, 3f), 2f);
// elsewhere, when the button is pressed:
platform.getEvents().trigger("activatePlatform");
```

---

#### Testing summary
- **Approach:** Mockito-based unit tests isolate physics without running Box2D.
- **Moving platforms:**
  - Spy Entity.getPosition() to deterministically hit reversal branch.
  - Verify setTransform and zero velocity at ends; nonzero velocity while moving.
- **Button-triggered platforms:**
  - Verify no movement while disabled; movement only after "activatePlatform".
  - Same transform/velocity checks as moving platforms.

Link: [[Platforms Test Plan](https://copilot.microsoft.com/chats/Platforms-Test-Plan)](Platforms-Test-Plan)
