To test the key collectable system, both the `KeyComponent` and the collision-driven pickup flow into the player’s `InventoryComponent` need to be tested. The primary path is: a key entity spawns uncollected, the player collides with it, the key’s ID is recorded, the inventory increments the matching item, and subsequent duplicate collisions with the same entity do not re-add. A supporting path verifies multiple distinct key entities of the same ID, and a negative path verifies that non-player collisions are ignored. JUnit assertions are the primary oracle.

Since `KeyComponent` stores a key identifier and delegates pickup to the collectable collision path, a single path confirms initial state and ID integrity, and a second path confirms pickup behaviour and duplicate-pickup guarding. The test plan for each behaviour is shown below.

### keyStartsUncollected

Spawned a `"pink-key"` via the factory and created the entity. Observed via JUnit that the player’s `InventoryComponent` does not initially contain `"pink-key"`. Retrieved the `KeyComponent` from the key entity and confirmed that it exists and returns its ID as `"pink-key"`, verifying ID storage and initial uncollected state.

### collectMarksAsCollected

Spawned a `"pink-key"` and created the entity. Triggered the key’s `collisionStart` event with the player to simulate pickup. Observed via JUnit that the player inventory now contains `"pink-key"`. Triggered `collisionStart` again on the same key entity and observed that the inventory count does not increase, confirming duplicate-pickup prevention for a single key instance. @tristy

### cannotCollectTwiceAcrossMultipleEntitiesOfSameId

Spawned two distinct key entities, both with ID `"pink-key"`, and created them. Triggered collision with the first, observed that inventory gained the key. Triggered collision with the second, observed that the inventory count increased by exactly one additional unit, confirming that separate entities correctly stack. Triggered the first key’s collision again and observed no further increment, confirming per-entity duplicate guarding while still allowing stacking from separate entities of the same ID.

### nonPlayerCollisionDoesNothing

Spawned a `"pink-key"` and created the entity. Triggered `collisionStart` with a non-player entity lacking an inventory. Observed via JUnit that the player’s total inventory count remains zero, confirming that non-player collisions do not trigger pickups.

### Observation Notes

JUnit assertions verified ID integrity, pickup, stacking across distinct entities, and duplicate-pickup prevention on the same entity. Optional logs can be used to trace that the key collision path executes for the player only and is ignored for non-player entities. If the key entity disables or unregisters itself on pickup, this can also be confirmed by observation; the current tests focus on inventory correctness and per-entity duplicate guarding.

### Pending / Future Tests

If the key is expected to despawn or hide after pickup, add an observation that the key entity disables or unregisters following the first collision. If events are emitted on pickup (e.g., “key\:collected”), add tests with a mock listener to confirm a single emission per entity and none on repeated collisions. If keys can be configured with different IDs or categories, add tests covering other IDs and mixed pickups to confirm independence from unrelated inventory items.
