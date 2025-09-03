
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
See (#) for detailed test coverage.  
Unit tests use **Mockito** to:
- Mock `PhysicsComponent` and `Body` to avoid running a full physics simulation.
- Verify `setLinearVelocity()` and `setTransform()` calls.
- Spy on `Entity` to control `getPosition()` for deterministic reversal tests.

## **Platforms Test Plan**  
*(Place this under “Test Plans” in the wiki navigation)*

### **Scope**
Covers unit testing for:
- `MovingPlatformComponent`
- `ButtonTriggeredPlatformComponent`

---

### **Test Objectives**
- Verify correct initialisation of movement parameters (`offset`, `speed`).
- Confirm continuous movement toward target.
- Confirm reversal logic when within `epsilon` distance of target.
- For button‑triggered platforms, verify:
  - Platform remains stationary when disabled.
  - Platform moves only after receiving `"activatePlatform"` event.

---

### **Test Environment**
- **Framework:** JUnit 5
- **Mocking:** Mockito (including `mockito-inline` for final classes)
- **Physics:** Box2D `Body` mocked to avoid real physics simulation
- **Entity:** Spied to override `getPosition()` for deterministic tests

---

### **Key Test Cases**
1. **Initialisation Test**  
   - Create component with known offset and speed.
   - Assert stored values match constructor arguments.

2. **Movement Toward Target**  
   - Mock position far from target.
   - Call `update()` and verify `setLinearVelocity()` called with non‑zero vector.

3. **Reversal at Target**  
   - Mock position exactly at target.
   - Call `update()` and verify:
     - `setTransform()` called with target position.
     - `setLinearVelocity()` called with `(0,0)`.

4. **Button Activation** *(ButtonTriggeredPlatformComponent only)*  
   - Without activation: verify no movement.
   - After triggering `"activatePlatform"`: verify movement occurs.

---

### **Notes**
- Tests are isolated — no shared mocks between platform and other component tests.
- Mockito verifications use `argThat()` for vector equality to avoid failures from floating‑point drift.

---

## How this ties back to your code edits
- **Component logic**: Everything in the “Technical Details” section comes directly from your `create()` and `update()` implementations in `MovingPlatformComponent` and `ButtonTriggeredPlatformComponent`.
- **Testing approach**: The “Test Plan” mirrors the Mockito + spy setup you used to fix the reversal logic and avoid null physics bodies.
- **Integration notes**: The event system and physics interactions you debugged in Sprint 1 are now explicitly documented for future devs.
