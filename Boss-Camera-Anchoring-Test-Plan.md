To validate the boss camera anchoring system, we test the BossAnchorComponent which maintains the boss entity at a fixed position relative to the camera viewport. The component overrides standard physics movement to keep the boss pinned to the left side of the screen while tracking camera vertical movement.

## Component Overview
The `BossAnchorComponent` provides the following key behaviours:
* Viewport Locking: Maintains fixed X-offset from left camera edge
* Vertical Tracking: Follows camera Y-position with configurable offset
* Physics Integration: Synchronises physics body with visual positioning
* Gravity Immunity: Disables gravity and rotation for stable positioning

## Test Strategy
Tests use mocked camera systems and physics components to verify positioning logic without full rendering pipeline. Both physics-enabled and physics-free scenarios are validated.

## BossAnchorComponentTest Coverage
## Camera Positioning
* `pinsOnCreateAndUpdate_NoPhysics() `- Verifies initial positioning and continuous camera viewport tracking

* `stableWhenCameraStatic()` - Confirms position stability during multiple updates without camera movement

* `followsCameraHorizontally()` - Tests correct horizontal tracking when camera moves laterally

* `verticalOffsetApplied()` - Validates correct application of Y-offset from camera center

## Physics Integration
`physicsBody_isTransformed()` - Tests physics body synchronisation including gravity disable, rotation lock, and position matching

## Error Handling
`nullCamera_noThrow()` - Ensures degradation when camera component returns null

## Positioning Logic
The component calculates boss position using:
```float left = cam.position.x - cam.viewportWidth * 0.5f;
float cx = left + marginX + entityWidth * 0.5f;
float cy = cam.position.y + offsetY;
```

## Integration Points
The component integrates with:
`CameraComponent` - For viewport dimensions and position data
`PhysicsComponent` - For body transformation and physics properties
`RenderService` - For camera access through the rendering system