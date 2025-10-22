## Overview
Enemies are AI-driven NPCs that act as hostile obstacles across all game levels. They are designed to pressure the player through movement and timing challenges - pursuing, patrolling or attacking depending on their variant. Some enemies react directly to the player's presence, while others maintain predictable patterns that shape how the player navigates an area.

All enemies are assembled through the `EnemyFactory` which provides a consistent framework for construction and behaviour. Each variant starts with the same foundation (physics, movement, colliders, AI Task container) that defines core behaviour in the game. Specialised components and AI tasks are then added to create variant-specific behaviours such as bombing, self-destruction or patrolling. This modular setup allows new enemies to be introduced easily.

## Assembly in Enemy Factory
The `EnemyFactory` defines how all enemy entities are constructed before being spawned into the world. Standard assembly is:
1. Base Construction: Foundational enemy with core systems for physics, movement, collision and AI.
2. Variant Configuration: Adds unique components for the chosen behaviour (e.g. bombing logic, patrol routes, self-destruction).
3. Task Registration: Assigns AI tasks that control movement, attacks, cooldowns and interactions with the player.
4. Optional Event Wiring: Wire up listeners for enemy activation (e.g. chase on player detection events)

Simple diagram of enemy factory with variant branches

## Enemy Types
| Variant | Description |
| -------- | ------- |
| [Base Drone](Base-Drone) | Minimal enemy that chases player on activation. |
| [Patrolling Drone](Base-Patrolling-Drone) | Extends base drone with default waypoint-based movement |
| [Bomber Drones](Bomber-Drone-Variants) | Equipped with cone light detection; hovers above target and drops bombs. |
| [Auto-Bomber Drone](Automatic-Bomber-Drone) | Patrols continuously and drops bombs at fixed intervals without activation. |
| [Self-Destruct Drone](Self-Destruct-Drone) | Chases the player and detonates on proximity. |
| [Boss Drone](Boss) | Larger enemy introduced in the final boss level. Chases the player, fires laser attacks, spawns self destruct drones and causes player death on contact. |


## Shared Behaviour and Activation

Most enemies follow a consistent activation pattern. They begin idle or patrolling, then transition to active pursuit or attack when triggered by the [[Enemy Activation System | Enemy Activation System]].

This activation structure allows level elements such as security lights to influence enemy behaviour by controlling which AI tasks are eligible for scheduling. In game areas, security cameras are linked via an `ActivationComponent` which registers detection events and relays them to the appropriate enemy entities.
This approach keeps activation logic centralised and easy to extend when introducing new triggers or enemy types.