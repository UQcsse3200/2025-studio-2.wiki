To achieve full coverage when testing the death zone system, both the `DeathZoneFactory` class and the `DeathZoneComponent` class need to be tested.  
Death zones are static hazards that defeat the player on contact. Since their behaviour is based on collisions and overridden health logic, the tests must verify that:  

1. Death zones cannot be damaged, healed, or destroyed.  
2. Collision with the death zone applies damage to the player only when the player is positioned above the zone.  
3. Collisions from below or invalid colliders do not trigger damage.  
4. The reset position logic can be configured and used in future player respawn handling.  

JUnit assertions are used as the primary oracle.  

---

## DeathZoneFactory Class  

Coverage of the `DeathZoneFactory` class is achieved by testing the `createDeathZone` method. The method should return an entity with the correct components, physics setup, and collider.  

### createDeathZone()  
- Verified via JUnit that the created entity contains:  
  - `PhysicsComponent` with `StaticBody` type  
  - `ColliderComponent` with box collider scaled correctly  
  - `DeathZoneComponent` configured with reset position  
- Observed that the collider dimensions align with the entity scale.  
- Optional visual test: enabling the `TextureRenderComponent` makes the death zone visible for debugging.  

---

## DeathZoneComponent Class  

This component overrides all health-related logic from `CombatStatsComponent` to make death zones invulnerable while ensuring they still apply damage.  

### testHealthMethodsDoNothing()  
- Observed that calling `setHealth()`, `addHealth()`, or `hit()` does not change health.  
- Verified that `isDead()` always returns `true`, ensuring the zone is treated as an always-active hazard.  

### testDamageFromAbove()  
- Spawned a player entity above the death zone.  
- Triggered the `damage()` method with the player’s collider.  
- Verified via JUnit that the player’s health decreases by the `baseAttack` value of the death zone.  

### testDamageFromBelowDoesNothing()  
- Positioned the player below the death zone.  
- Triggered `damage()` and verified the player’s health did not change.  
- Confirms that only valid top-side collisions apply damage.  

### testDamageWithNullColliderDoesNothing()  
- Called `damage(null)` on the death zone.  
- Verified that no exception occurs and no damage is applied.  

---

## Extensibility Tests (Future Work)  
- **Reset Position Logic**: Once player respawn handling is implemented, add tests to confirm that the player is moved to the configured reset position.  
- **Event Hooks**: Add tests to verify that custom events (e.g., `onPlayerDeath`) are triggered on collision.  
- **Variants**: Future hazard variants (lava, spikes, poison zones) can reuse this plan with adjusted damage rules.  

---
