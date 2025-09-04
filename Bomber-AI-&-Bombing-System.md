## Overview
This page provides an overview of the bomb attacks performed by Bomber Drone entities. The key idea is that they attack from above the target, first moving to a firing position in `BombChaseTask`, then entering an attack mode (`BombDropTask`) to begin dropping bombs. The `Bomb` entity created with `ProjectileFactory` handles countdown, damage, knock back, and spawning the explosion VFX. The explosion animates once and cleans itself up.

Core classes discussed here: `BombChaseTask`, `BombDropTask` 

For information on projectiles and animations, see [[Projectiles & Explosions | Projectiles & Explosions]].
