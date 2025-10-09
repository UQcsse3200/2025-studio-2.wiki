To validate the boss touch kill mechanics, we test `BossTouchKillComponent` which provides instant-kill collision detection with layer filtering. The component handles collision events and validates target eligibility before applying effects

## Component Overview
The BossTouchKillComponent provides the following key behaviours:

* Layer-Based Filtering: Only processes collisions with specified target layers

* Component Validation: Verifies target entities have required combat components

* Collision Event Handling: Responds to physics collision start events

## Test Strategy
Tests use the `GameExtension `for physics service integration and mock complex dependencies like explosion effects. Focus is on collision filtering and eligibility checks

## BossTouchKillComponentTest Coverage
### Collision Filtering
`shouldNotAttackOtherLayer()` - Verifies collisions with non-target physics layers are properly ignored
`shouldNotAttackWithoutCombatComponent()` - Ensures handling when collision target lacks combat stats component

### Collision Processing
The component validates collisions through:
* Fixture ownership check (hitbox verification)

* Physics layer matching against targetLayer

* `CombatStatsComponent` presence on target entity

## Integration Points
The component integrates with:
`PhysicsService` - For collision detection and layer management
`HitboxComponent` - For collision fixture identification
`CombatStatsComponent` - For target health and damage application
`ExplosionFactory` - For black hole visual effects (future implementation)

## Test Environment
Tests use `@ExtendWith(GameExtension.class)` for physics service support and load required assets for effects through ResourceService