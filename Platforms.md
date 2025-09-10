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

- **Purpose:** Moves continuously between a start and a target position by a fixed offset at a fixed speed, reversing direction at each end. Axis locking is applied if the offset is purely horizontal or vertical to prevent unintended diagonal movement.

- **Factory:**
  - `PlatformFactory.createMovingPlatform(Vector2 offsetWorld, float speed)`

- **Component:** `MovingPlatformComponent`
  - **Key fields:**  
    - `offset` – relative world movement from spawn position  
    - `speed` – units per second  
    - `epsilon` – snap threshold to avoid jitter at target  
    - `forward` – current travel direction (start → end or end → start)  
    - `lastPos`, `passengerOffsets`, `passengers` – reserved for passenger tracking (not currently active in latest code)
  - **create():**
    - Retrieves `PhysicsComponent`
    - Reads `start` from `entity.getPosition()`
    - Computes `end = start + offset`
    - Locks axis if `offset.x == 0` or `offset.y == 0`
    - Stores `lastPos` for potential passenger tracking
  - **update():**
    - Chooses `target` based on `forward` flag
    - If within `epsilon` distance:
      - `body.setTransform(target, angle)`
      - `setLinearVelocity(0,0)`
      - Reverse `forward` direction
    - Else:
      - Calculate direction vector toward `target`
      - Normalize and scale by `speed`
      - `setLinearVelocity(direction)`

- **Physics:**
  - Body type: `KinematicBody`
  - Collider: `OBSTACLE`, friction set to `7f` in factory

- **Rendering:**
  - Texture: `images/platform.png`, scaled to body

**Example usage:**
```java
var platform = PlatformFactory.createMovingPlatform(new Vector2(5f, 0f), 2f);
// spawn in your GameArea at desired position
```

---
#### Button‑triggered platforms

- **Purpose:** Remains idle until activated by an in‑world button, then moves between its start and end positions. Supports back‑and‑forth travel with mid‑trip input lockout to prevent interruptions.

- **Factory:**
  - `PlatformFactory.createButtonTriggeredPlatform(Vector2 offsetWorld, float speed)`

- **Component:** `ButtonTriggeredPlatformComponent`
  - **Key fields:**
    - `offset` – relative movement from current idle position  
    - `speed` – units per second  
    - `epsilon` – snap threshold for arrival detection  
    - `start` and `end` – recomputed each activation to avoid drift  
    - `state` – one of:
      - `IDLE_AT_START`
      - `MOVING_TO_END`
      - `IDLE_AT_END`
      - `MOVING_TO_START`
  - **create():**
    - Retrieves `PhysicsComponent`
    - Registers listener for `"activatePlatform"` event → calls `onActivate()`
  - **onActivate():**
    - Ignores input if `state` is `MOVING_TO_END` or `MOVING_TO_START`
    - If `IDLE_AT_START`:
      - Sets `start = currentPos`
      - Sets `end = start + offset` (axis‑locked if needed)
      - State → `MOVING_TO_END`
    - If `IDLE_AT_END`:
      - Sets `end = currentPos`
      - Sets `start = end − offset` (axis‑locked if needed)
      - State → `MOVING_TO_START`
  - **update():**
    - If moving:
      - Calculate direction toward `target` (`end` or `start` depending on state)
      - If within `epsilon`:
        - Snap to target with `body.setTransform(target, angle)`
        - Stop movement with `setLinearVelocity(0,0)`
        - State → corresponding idle state
      - Else:
        - Normalize direction and scale by `speed`
        - Apply with `setLinearVelocity(direction)`

- **Physics:**
  - Body type: `KinematicBody`
  - Collider: `OBSTACLE`

- **Rendering:**
  - Texture: `images/platform.png`

**Example usage:**
```java
var platform = PlatformFactory.createButtonTriggeredPlatform(new Vector2(0f, 3f), 2f);
// elsewhere, when the button is pressed:
platform.getEvents().trigger("activatePlatform");
```
---

#### Testing summary
- **Approach:** Mockito‑based unit tests isolate physics without running Box2D.

- **Moving platforms:**
  - Spy `Entity.getPosition()` to deterministically hit the reversal branch.
  - Verify `setTransform()` is called and velocity is zero at both ends.
  - Verify velocity is non‑zero while moving toward the target.
  - Confirm axis locking works when offset is purely horizontal or vertical.

- **Button‑triggered platforms:**
  - Verify no movement while in `IDLE_AT_START` or `IDLE_AT_END` states.
  - Trigger `"activatePlatform"` and confirm:
    - State changes to `MOVING_TO_END` or `MOVING_TO_START` as appropriate.
    - Platform moves toward the correct target.
  - Verify mid‑trip activation events are ignored.
  - On arrival within `epsilon`:
    - Platform snaps to target position.
    - Velocity is set to zero.
    - State changes to the correct idle state.
  - Same transform/velocity checks as moving platforms.

Link: [Platforms Test Plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Platforms-Test-Plan)
