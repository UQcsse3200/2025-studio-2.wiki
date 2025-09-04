## Overview
Projectiles and explosions are spawned via dedicated factories and come pre-wired with physics, combat and animation components.

### Key Interactions
* `BombDropTask` decides when to attack and calls `ProjectileFactory.createBomb()`
* Damage and knockback are applied by the `BombComponent` on the **bomb** (not by the explosion VFX)
* `ExplosionFactory.createExplosion()` creates a short-lived VFX entity
* `ExplosionAnimationController` plays the animation once then disposes the VFX entity

See [[Bomber AI | Bomber AI & Bombing System]] for when/why spawning happens.


## Bomb Projectiles
Bombs are the standard projectile built in the `ProjectileFactory`. It spawns at a specified position, falls under gravity, and detonates after a short delay or on impact.

### Design
Designs for bomb animations: 

![big_boy](https://github.com/user-attachments/assets/ecef1c9e-4560-45ea-81c3-479c81694add)
![red_dragon](https://github.com/user-attachments/assets/71278a8a-773b-49b2-a8d4-44a22932fee7)
![missile](https://github.com/user-attachments/assets/770adfbf-0777-4c04-8a84-28dbc7316a03)


### Core Components
* `PhysicsComponent`: Enables gravity and velocity (`DynamicBody`)
* `ColliderComponent`: Solid collision with terrain (`NPC Layer`)
* `HitboxComponent`: For inflicting damage (`NPC Layer`)
* `CombatStatsComponent`: Default 1 base attack
* `BombComponent`: Handles countdown, landing, explosion, damage and knockback

### Expected Behaviour
1. Spawn: Bomb appears at a given position (typically centre of bomber drone)
2. Fall: Gravity pulls it down toward target
3. Collision:
    * On collision with obstacle, lands and starts blinking
    * On collision with player, explodes immediately
4. Explosion: Detonates after `explosionDelay` or on collision. Applies damage and knockback to `targetLayer` entities (usually `PLAYER`)
5. Cleanup: Bomb disappears, disposes after explosion

## Linear Projectiles
Add this section for future implementations

## Explosions
Explosions are short-lived VFX entities spawned when bombs detonate by the `ExplosionFactory`. They play an animation once then dispose automatically.

### Design
Designs for explosion animations:

![bombEffect](https://github.com/user-attachments/assets/6c781e03-de97-4a32-9977-b88646a3beb1)
![elec_laser](https://github.com/user-attachments/assets/da60e563-ea74-4475-bcce-bb5bd12dab57)
![bombEffectGreen](https://github.com/user-attachments/assets/1cd502fd-18d6-48d1-bc42-36f9aac3cd76)

### Core Components
* `AnimationRenderComponent`: Loads `"bomb_effect"` animation (play mode: `NORMAL`, one-shot)
* `ExplosionAnimationController`: Starts an animation on `create()`, monitors completion, and disposes the entity when finished

### Expected Behaviour
1. Spawn: Explosion entity created at the centre of the bomb's detonation
2. Animation: Plays `"bomb_effect"` once
3. Cleanup: Disposed of after animation finishes

Note: The explosion here is **visual only**. Damage and knockback are applied by the bomb's `BombComponent`.

## Usage Examples
Spawn a bomb inside `BombDropTask`:
```
Entity bomb = ProjectileFactory.createBomb(
    owner.getEntity(), // Source
    bombSpawnPos,      // Bomb spawn position
    targetPos,         // Target land position
    2.0f,    // Explosion delay
    2.5f,    // Explosion radius
    5        // Damage override default 1
);
ServiceLocator.getEntityService().register(bomb);
```

Trigger a one-shot explosion VFX (no damage, just visuals)
```
Entity explosionVFX = ExplosionFactory.createExplosion(
    position,    // Where explosion should occur
    3f           /// Radius of explosion
);
ServiceLocator.getEntityService().register(explosionVFX);
```
