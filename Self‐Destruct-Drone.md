### Overview

The Self-Destruct Drone is a fast, kamikaze-style enemy designed for close range pressure. It chases the player when activated and detonates on contact or when the target moves out of range. Unlike other drones, it never resets or patrols. Once activated, it's only purpose is to explode on the player.

This behaviour combines chase logic of standard drones with the explosive behaviour provided by the [[Self Destruction System | Enemy Drone Self Destruction System]].

## Implementation

Created with:
```
EnemyFactory.createSelfDestructionDrone(Entity target, Vector2 spawnPos)
```

This factory method builds on the base drone framework but adapts it for a one-way attack run. The drone has faster movement and adds the `SelfDestructComponent` to handle explosion logic. Like the majority of bomb variants, it integrates with the [[Enemy Activation System | Enemy Activation System]]. When an `"enemyActivated"` event is triggered, the `ChaseTask` and `CooldownTask` are made eligible for scheduling in `AITaskComponent`.

_In `EnemyFactory.createSelfDestructionDrone`:_

<img width="677" height="280" alt="Screenshot 2025-10-09 at 6 00 00 am" src="https://github.com/user-attachments/assets/ffd54b5d-44d7-4c4f-8883-ab9d72cb9cf7" />

Key components used are:
* `CombatStatsComponent` to set health and attack values
* `SpawnPositionComponent` for initial placement (no respawn loop unless level is reset)
* `DroneAnimationController` manages animation transitions
* `SelfDestructComponent` monitors proximity to player and triggers detonation appropriately.

## Expected Behaviour
Behaviour Pattern: Spawn -> Activate -> Chase -> Explosion -> Disable

It begins hovering at its spawn position. When `"enemyActivated"` is triggered, it accelerates toward the target.
On reaching the player (within collision radius) or if the target escapes beyond 30 units, the `SelfDestructComponent` triggers an explosion:

* Deals immediate damage
* Plays the bomb_effect animation and the explosion sound.
* Disables its physics body after animation end (bomb_effectEnd event).

The drone never respawns or cools down, it either explodes or is destroyed.

## Example Usage
```
Vector2 p(int x, int y) { 
    return terrain.tileToWorldPosition(new GridPoint2(x, y)); 
}

Entity selfDrone = EnemyFactory.createSelfDestructionDrone(player, p(8, 11));
spawnEntityAt(selfDrone, new GridPoint2(8, 11), true, true);
```