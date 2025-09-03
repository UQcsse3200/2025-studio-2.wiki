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