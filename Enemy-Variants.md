## Overview
Enemies are AI-driven NPCs that act as hostile obstacles throughout the game. They appear across multiple levels and are designed to challenge the player through pursuit, patrols or explosive attacks. Enemies are assembled in `EnemyFactory` with a set of base components common to all variants (physics, movement, colliders, AI task component). Additional components are added for unique variant functionality, same with AI Tasks.

## Enemy Factory
The `EnemyFactory` defines how all enemy entities are constructed before being spawned into the world. Each factory method creates a new enemy variant by
1. Building a base enemy entity that provides foundational enemy foundations (physics, movement, collision, AI)
2. Adding variant=-specific components (e.g. bombing logic, patrol routes, self destruction)
3. Registering AI tasks that control behaviour and interaction with the player

Simple diagram of enemy factory with variant branches

## Enemy Types
| Variant | Description |
| -------- | ------- |
| [Base Drone](Base-Drone) | Minimal enemy that chases player on activation. |
| [[Patrolling Drone | Base Patrolling Drone]] | Extends base drone with default waypoint-based movement |
| [[Bomber Drones | Bomber Drone Variants ]] | Equipped with cone light detection; hovers above target and drops bombs. |
| [[Auto-Bomber Drone | Automatic Bomber Drone ]] | Patrols continuously and drops bombs at fixed intervals without activation. |
| [Self-Destruct Drone](Self-Destruct-Drone) | Chases the player and detonates on proximity. |