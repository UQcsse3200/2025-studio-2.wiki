Factory wiring in `ProjectileFactory` and `ExplosionFactory` must be verified, along with core gameplay behaviour of bombs (bomb countdown, damage, VFX disposal). The AI task logic is out of scope for this test plan, which focuses on the projectile/explosion entities.

For the testing environment, register the required `PhysicsService`, `RenderService`, `EntityService` and `ResourceService`.

## ProjectileFactory
This class is responsible for building projectile entities, notably bombs via `createBomb()` and `createProjectiles()` (reserved for future implementations).

Tests include `createBomb_shouldHaveCorrectComponents()`, `createBomb_shouldHaveCorrectProperties()`, `createProjectile_shouldHaveCorrectComponents()` and `createProjectile_shouldHaveCorrectProperties()`. These verify that the correct components are attached to bomb and projectile entities, with the expected physics, layers, and initial motion.

## ExplosionFactory
This class is responsible for spawning one-shot explosion VFX entities. The `createExplosion_shouldHaveRequiredComponents()` test asserts that the required components are attached the entity. The `createExplosion_shouldSetCorrectProperties()` test verifies that the position and scale are set correctly, and that the `"bomb_effect"` animation is available.

## BombComponent
Current coverage is basic but verifies that a `DisposalComponent` is attached when a `BombComponent` is created (`addDisposalComponentOnCreate()` test) and no premature detonation happens on the first update (`doesNotExplodeImmediately()`). Planned extensions to achieve greater test coverage include verifying that the bomb explodes after a delay, simulating collision with `PhysicsLayer.PLAYER` and asserting immediate detonation, and checking that the disposal scheduling takes place as expected. 