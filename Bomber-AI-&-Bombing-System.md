## Overview
This page provides an overview of the bomb attacks performed by Bomber Drone entities.

**Implementation (High-Level)**
* `BombChaseTask`: Task that moves the entity above a target, then handover to `BombDropTask` when in the drop zone
* `BombDropTask`: Task that makes an entity drop bombs. Calls `ProjectileFactory.createBomb()`
* `BombComponent`: Handle countdown, land detection, damage and knockdown. Spawn explosion VFX
* `ExplosionAnimationController`: Play an explosion animation exactly once before disposing

For more detail on how `ProjectileFactory`, `BombComponent` and `ExplosionFactory` interact, see [[Projectiles & Explosions | Projectiles & Explosions]]. 

This page will focus on the core AI tasks behind bomb attacks: `BombChaseTask` and `BombDropTask.`.