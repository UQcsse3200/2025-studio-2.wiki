
## **Dynamic Platforms**  

### **Overview**
The Dynamic Platforms system introduces moving surfaces that can carry the player or other entities between points in the game world.  
Two main components were implemented in Sprint 1:
- **`MovingPlatformComponent`** — continuously moves between two points.
- **`ButtonTriggeredPlatformComponent`** — remains stationary until activated by an in‑game button.

These platforms add verticality and timing‑based challenges to levels, inspired by classic platformers.

---

### **Technical Details**
**Files:**  
- `core/src/main/java/com/csse3200/game/components/platforms/MovingPlatformComponent.java`  
- `core/src/main/java/com/csse3200/game/components/platforms/ButtonTriggeredPlatformComponent.java`

**Key ECS Concepts:**
- Both extend `Component` and are attached to an `Entity` representing the platform.
- Use `PhysicsComponent` to manipulate a Box2D `Body` for movement.
- `create()` caches the platform’s start position and calculates the target position (`start + offset`).
- `update()`:
  - Calculates direction vector toward the target.
  - Moves at a fixed `speed` until within `epsilon` distance, then snaps to target and reverses direction.
  - `ButtonTriggeredPlatformComponent` only updates movement if `enabled` is `true`.

---

### **Integration**
- **Events:** `ButtonTriggeredPlatformComponent` listens for `"activatePlatform"` events from a `ButtonComponent`.
- **Physics:** Movement is frame‑rate‑independent and interacts with Box2D collision detection.
- **Level Design:** Platforms can be configured with different offsets, speeds, and triggers to create varied gameplay.

---

### **Testing**
See [Platforms Test Plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Platforms-Test-Plan) for detailed test coverage.  
Unit tests use **Mockito** to:
- Mock `PhysicsComponent` and `Body` to avoid running a full physics simulation.
- Verify `setLinearVelocity()` and `setTransform()` calls.
- Spy on `Entity` to control `getPosition()` for deterministic reversal tests.