## Overview
Projectiles and explosions are spawned via dedicated factories. Returned entities are configured with the required physics, combat and animation components. The `BombDropTask` is responsible for deciding when to attack and calling `ProjectileFactory.createBomb()` to spawn a bomb at an enemy's current position. For more detail, visit [[Bomber AI || Bomber AI & Bombing System]].

## Bomb Projectiles
Bombs are the standard projectile created by bomb-type enemies (e.g. Bomber Drone) with the `ProjectileFactory`. This entity spawns at a specified position, falls under gravity, and detonates after a short delay or on impact.

### Design
Simple bomb animation

![big_boy](https://github.com/user-attachments/assets/ecef1c9e-4560-45ea-81c3-479c81694add)
![red_dragon](https://github.com/user-attachments/assets/71278a8a-773b-49b2-a8d4-44a22932fee7)
![missile](https://github.com/user-attachments/assets/770adfbf-0777-4c04-8a84-28dbc7316a03)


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

## Explosions
Explosions are short-lived VFX entities spawned when bombs detonate by the `ExplosionFactory`. They play an animation once then dispose automatically.

### Design
Simple explosion animation effect

![bombEffect](https://github.com/user-attachments/assets/6c781e03-de97-4a32-9977-b88646a3beb1)
![elec_laser](https://github.com/user-attachments/assets/da60e563-ea74-4475-bcce-bb5bd12dab57)
![bombEffectGreen](https://github.com/user-attachments/assets/1cd502fd-18d6-48d1-bc42-36f9aac3cd76)

### Core Components
* `AnimationRenderComponent`: Loads `"bomb_effect"` animation
* `ExplosionAnimationController`: Starts an animation on `create()`, monitors completion, and disposes the entity when finished

### Expected Behaviour
1. Spawn: Explosion entity created at bomb's detonation centre
2. Animation: Plays `"bomb_effect"` once
3. Cleanup: Disposed of after animation finishes