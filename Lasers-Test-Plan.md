# Lasers Test Plan

To test laser behaviour extensively, we need to test both the `LaserEmitterComponent` and the `LaserRenderComponent` for full coverage. All previous interacting components with the lasers have been tested elsewhere so the only focus of these test are the laser calculations themselves.

# LaserEmitterComponent

The laser emitter computes a list of collision points for a laser beam, reflecting off of mirrors (`LASER_REFLECTOR`), stopping on blocker (all other physics layers), pinging detectors (`LASER_DETECTOR`), and damaging/knocking back the player (`PLAYER`). It also manages a hit-light entity when a lighting service is present.

Throughout the tests:
* `ResourceService` and `RenderService` are mocked.
* `EntityService` is real (for entity registration).
* `PhysicsService` is injected per test with a scriptable `TestPhysicsEngine` class to control raycasts.
* Floating-point assertions use a small epsilon due to the tiny anti-rehit nudge in the laser emitter code.

### `create`

Ensures the component has everything it needs when created.

* **`create_shouldThrowIfPhysicsMissing()`**, registers a `PhysicsService(null)`, attaches `LaserEmitterComponent` to an entity, and asserts `create()` throws `IllegalStateException`. This proves we fail fast when a physics engine is missing.

### `update`

This does the heavy lifting including, casting the ray, collecting hit points, reflecting as needed, stop blockers, and respect `MAX_DISTANCE` and `MAX_REBOUNDS`. We validate these calculation using a scripted physics engine which will return predetermined raycast results.
* **`positionsContainStartAndMaxDistanceEndWhenNothingHit()`**, Engine always misses. After `update()`, we expect exactly two points: start (entity position + center offset of `(0.5f, 0.5f)`), and end at `MAX_DISTANCE` along `dir`. This confirms straight-line behaviour and start offset math.
* **`stopsAtFirstBlockingHit()`**, engine returns a single blocking hit 20 units out. We expect two points: start and the hit point (where the block is). Confirms that blockers end the beam.
* **`laserDirectionAffectsRay()`**, engine once again always misses, but direction is set to `90 deg`. We expect the end point 50 units up from start. Confirms directional math and unit vector rotation.
* **`reflectsOffVerticalMirror_reversesX()`**, first hit is a reflector with normal `(-1, 0)` at +20 in X direction. Reflection flips X-direction to negative, remaining 30 units travel left. We assert the three points (start, hit, final-end). Confirms reflection formula `r = d - 2(d·n)n`.
* **`reflectsUpFromFortyFiveDegMirror()`**, reflector normal `(-sqrt(1/2), sqrt(1/2))` reflects `(1,0)` to `(0,1)`. After a 10 unit hit, remaining 40 units go straight up. We assert the three points. Confirms `45 deg` reflect math.
* **`twoReflections_chainAcrossLShape()`**, two mirrors: right -> up -> left (an "L" like path). We assert four points (start, hit1, hit2, end) with a slightly larger epsilon because of the post-hit nudge. Confirms multiple bounces and correct distance.

## TestPhysicsEngine (stub)

A FIFO queue based `PhysicsEngine` used by all test:
* `scripted(plan)` feeds a queue of `Result`'s (miss/block/reflect)
* `alwaysMiss()` convenience for straight shots
* `blockingHit(pt)` produces a hit with `fixture = null` (treated as blockers)`
* `reflectorHit(pt, normal)` builds a tiny Box2D fixture with `LASER_REFLECTOR` layer, returning the provided point/normal
* `raycast` pops the next `Result` and writes `RaycastHit` accordingly

This gives deterministic geometry without stepping a real physics world. 

# LaserRenderComponent

Renders a beam made of N-1 segments from `positions[0..N-1]`. Each segment draws `GLOW_STEPS` with expanding rendered layers under additive blending (`SRC_ALPHA, ONE`), then, draws the core rendered layer under standard alpha blending (`SRC_ALPHA, ONE_MINUS_SRC_ALPHA`). The "pixel" being rendered is a 1x1 texture stretched to segment length/beam thickness, rotated to match the segment angle.

Throughout these tests;
* `LaserEmitterComponent` is mocked to return specific `List<Vector2>`
* `SpriteBatch` is mocked; we verify calls and call order.
* We bypass `create()` texture setup by injecting the private `pixel` field and the `emitter` via reflection, so tests stay focused on draw logic

### `draw`

For each segment it:
* computes `len` and `angleDeg` via `atan2`
* flushes the batch
* switches to additive blending
* draws glow layers from outer to inner (descending `s`), each with thicker `t` to lower alpha
* flushes, restores normal blending
* draws core layer with fixed thickness
* finally resets batch colour to white

The following tests were run to ensure functionality:
<p>


* **`draw_shouldDrawCoreProperly()`**, two-point path (diagonal). Verifies:
  * `flush()` (happens at least once)
  * batch colour is set to beam colour for core
  * a `draw()` call with the expected origin, size (`len * THICKNESS`), and rotation (`angleDeg`)
  * colour is reset to (`1, 1, 1, 1`) after rendering

* **`draw_shouldDoGlowPassBeforeCore()`**, verifies strict call order for one segment. Confirms glow-first, additive blending, and the correct per-step thickness/alpha math:
  * `flush()`
  * `setBlendFunction(SRC_ALPHA, ONE)`
  * [loop of `setColor(glow)` and `draw()` `GLOW_STEPS` times]
  * `flush()`
  * `setBlendFunction(SRC_ALPHA, ONE_MINUS_SRC_ALPHA)`
  * (core draw happens later and not asserted here)
 
* **`draw_shouldDoMultipleCoreDraws()`**, three points (two segments). Verifies:
  * `flush()` twice per segment (pre-glow and pre-core draws), so 4 total
  * per-segment core draw order (in order verification)
  * correct `draw()` parameters for each core,
  * final reset to white

# Visual Checks

Laser were tested and checked extensively through visual inspection and play testing to ensure there were no unexpected bugs and that laser performed smoothly while still looking good.





