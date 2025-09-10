#### Scope
Unit tests for:
- MovingPlatformComponent
- ButtonTriggeredPlatformComponent
- Static platforms (sanity checks only)

---

#### Environment
- JUnit 5
- Mockito (inline where needed)
- Physics mocked via `PhysicsComponent` and `Body`
- Spy `Entity` where control over `getPosition()` is required

---

#### Test cases

- **MovingPlatformComponent**
  - **Initialisation:**
    - Assert `offset` and `speed` are stored from constructor.
  - **Movement toward target:**
    - Given position far from target → `update()` → verify `setLinearVelocity()` called with non‑zero vector.
  - **Reversal at endpoint:**
    - Position exactly at target → `update()` → verify:
      - `setTransform(target, angle)` called
      - `setLinearVelocity(Vector2.Zero)` called
    - Confirm `forward` flag toggles so next update moves toward opposite endpoint.
  - **Axis locking:**
    - When offset is purely horizontal or vertical, confirm movement occurs only along that axis.

- **ButtonTriggeredPlatformComponent**
  - **Initial state:**
    - On creation, `state` is `IDLE_AT_START`.
  - **First activation:**
    - Trigger `"activatePlatform"` → verify `state` changes to `MOVING_TO_END`.
  - **Movement when active:**
    - After activation, `update()` → verify `setLinearVelocity()` called.
  - **Arrival at end:**
    - Simulate body position at `end` → `update()` → verify:
      - `state` changes to `IDLE_AT_END`
      - Velocity set to zero
  - **Second activation:**
    - From `IDLE_AT_END`, trigger `"activatePlatform"` → verify `state` changes to `MOVING_TO_START`.
  - **Mid‑trip input lockout:**
    - While moving, trigger `"activatePlatform"` again → verify `state` remains unchanged.
  - **Endpoint snap:**
    - On arrival within `epsilon`, platform snaps to target and stops.

- **Static platform checks**
  - **Body type:** Created as `StaticBody`.
  - **No movement:** No transform changes in `update()` (if present), or component has no `update()` method.

---

#### Notes
- Use `argThat` for vector/float comparisons to avoid precision issues.
- For `MovingPlatformComponent`, spy the `Entity` and override `getPosition()` to simulate deterministic start/end positions.
- For `ButtonTriggeredPlatformComponent`, use reflection in tests to inspect the private `state` enum for precise assertions.
- Axis locking should be verified in both moving and button‑triggered platforms to ensure no unintended diagonal movement.

---

## How the files work together

#### Factory wiring
- **PlatformFactory** centralises creation:
  - **Static:** `StaticBody` + `Collider(OBSTACLE)` + `Texture` → `scaleEntity()`
  - **Moving:** `KinematicBody` + `Collider(OBSTACLE, friction 7f)` + `MovingPlatformComponent` → `scaleEntity()`
  - **Button‑triggered:** `KinematicBody` + `Collider(OBSTACLE)` + `ButtonTriggeredPlatformComponent` → `scaleEntity()`
- Guarantees consistent physics layers, body types, and rendering across levels.

#### Component lifecycle
- **create():**
  - Acquire `PhysicsComponent`.
  - Cache reference positions (`start`/`end`).
  - Register event listeners (button‑triggered).
- **update():**
  - Compute target and direction.
  - Apply velocity or snap transform based on `epsilon`.
  - Flip state (`forward` for moving platform; `state` enum for button‑triggered).

#### Physics choices
- **StaticBody:** Immovable geometry; zero cost at runtime.
- **KinematicBody:** Script‑driven motion (velocity/transform set in code); doesn’t respond to forces.
- **Collider layer:** `PhysicsLayer.OBSTACLE` ensures correct collision behaviour.
- **Friction:** Moving platforms use higher friction (7f) to help “carry” entities.

#### Rendering
- `TextureRenderComponent("images/platform.png")` + `scaleEntity()` sizes the sprite to match the collider/body.

#### Events
- Button‑triggered platform listens for `"activatePlatform"` on its entity’s event bus.
- Buttons or triggers in the game should fire this event on the target platform entity.

---

## Optional improvements and gotchas
- **Consistency of position source:**
  - MovingPlatformComponent uses `entity.getPosition()` for start/end.
  - ButtonTriggeredPlatformComponent uses `physics.getBody().getPosition()`.
  - Consider standardising to one source for robustness.
- **Epsilon choice:**
  - `0.05f` works well for snapping; adjust if jitter occurs.
- **Passenger handling:**
  - `MovingPlatformComponent` contains passenger tracking fields but no active logic — implement if needed.
- **Visual variety:**
  - All platforms currently use the same texture; consider adding variations.
