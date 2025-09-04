## Overview
Projectiles and explosions are spawned via dedicated factories. Returned entities are configured with the required physics, combat and animation components.

## Bomb Projectiles
Bombs are the standard projectile created by bomb-type enemies (e.g. Bomber Drone). This entity spawns at a specified position, falls under gravity, and detonates after a short delay or on impact.

### Design
(Assets)

### Core Components
* `PhysicsComponent`: Enables gravity and velocity
* `ColliderComponent`: Solid collision with terrain
* `HitboxComponent`: For inflicting damage
* `CombatStatsComponent`: Default 1 base attack
* `BombComponent`: Handles countdown, landing, explosion, damage and knockback

### Expected Behaviour
1. Spawn: Bomb appears at a given position
2. Fall: Gravity pulls it down
3. Collision:
    * On collision with obstacle, lands and starts blinking
    * On collision with player, explodes immediately
4. Explosion: Detonates after `explosionDelay` or on collision
5. Cleanup: Bomb disappears, disposes after explosion

## Linear Projectiles
Add this section for future implementations