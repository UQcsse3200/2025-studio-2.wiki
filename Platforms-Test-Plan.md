#### Scope
Unit tests for:
- MovingPlatformComponent
- ButtonTriggeredPlatformComponent
- Static platforms (sanity checks only)

#### Environment
- JUnit 5
- Mockito (inline where needed)
- Physics mocked via PhysicsComponent and Body
- Optional: Spy Entity for position control

#### Test cases

- **MovingPlatformComponent**
  - **Initialisation:**
    - Assert offset and speed stored from constructor.
  - **Movement toward target:**
    - Given position far from target → update() → verify setLinearVelocity(non-zero)
  - **Reversal at endpoint:**
    - Position at target → update() → verify setTransform(target, angle) and setLinearVelocity(0,0)
  - **Direction toggling:**
    - After reversal, next update moves toward the opposite endpoint.

- **ButtonTriggeredPlatformComponent**
  - **Disabled by default:**
    - update() does nothing (no velocity changes).
  - **Activation:**
    - Trigger "activatePlatform" → update() → verify motion.
  - **Endpoint snap:**
    - Position at target → verify setTransform and zero velocity.
  - **(Optional enhancement) Toggle direction on arrival:**
    - If implemented, verify forward flips when snapping.

- **Static platform checks**
  - **Body type:** Created as StaticBody.
  - **No movement:** No transform changes in update() (if present); or component has no update.

#### Notes
- Use argThat for vector/float comparisons to avoid precision flakes.
- For moving platforms that read Entity.getPosition(), spy the Entity and override getPosition() where deterministic arrival is needed.

---

## How the files work together

#### Factory wiring
- **PlatformFactory** centralizes creation:
  - **Static:** StaticBody + Collider(OBSTACLE) + Texture → scaleEntity()
  - **Moving:** KinematicBody + Collider(OBSTACLE, friction 7f) + MovingPlatformComponent → scaleEntity()
  - **Button-triggered:** KinematicBody + Collider(OBSTACLE) + ButtonTriggeredPlatformComponent → scaleEntity()
- This guarantees consistent physics layers, body types, and rendering across levels.

#### Component lifecycle
- **create():**
  - Acquire PhysicsComponent.
  - Cache reference positions (origin/start/end).
  - Register event listeners (button-triggered).
- **update():**
  - Compute target and direction.
  - Apply velocity or snap transform based on epsilon.
  - Flip state (moving platform flips forward; button platform can optionally flip).

#### Physics choices
- **StaticBody:** Immovable geometry; zero cost at runtime.
- **KinematicBody:** Script-driven motion (you set velocity/transform); doesn’t respond to forces.
- **Collider layer:** PhysicsLayer.OBSTACLE ensures player/world collision behaves as expected.
- **Friction:** For moving platforms, a higher Collider friction (7f) helps “carry” entities.

#### Rendering
- TextureRenderComponent("images/platform.png") + scaleEntity() sizes the sprite to the collider/body so visuals match physics.

#### Events
- Button-triggered platform listens on its entity’s event bus for "activatePlatform".
- Buttons elsewhere should trigger that event on the target platform entity (directly or via a mediator).

---

## Optional improvements and gotchas

- **Consistency of position source:**
  - MovingPlatformComponent uses entity.getPosition() for start/end and current pos.
  - ButtonTriggeredPlatformComponent uses physics.getBody().getPosition().
  - If your engine doesn’t always sync entity and body positions every frame, consider standardising on physics.getBody().getPosition() in both for robustness.

- **Direction toggle in ButtonTriggeredPlatformComponent:**
  - Currently, when snapping at endpoint you set active = false but don’t flip forward.
  - If you want true back-and-forth motion while enabled, add:
    - forward = !forward; after snapping.

- **Epsilon choice:**
  - 0.05f works well for snapping; adjust if platforms appear to “jitter” at endpoints.

- **Friction and carrying:**
  - You set friction to 7f for moving platforms. If players slide off, increase slightly; if they stick too much, reduce.