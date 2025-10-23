## Overview
The boss spawns self-destruct drones in phases that are unlocked by the player crossing X-axis triggers. 
**Each phase defines**:

* Drone variant (atlas + speed): SCOUT, CHASER, BRUTAL

* Spawn interval (seconds)

* Max concurrent drones on the field

* Total to spawn in the phase

* Windup time before each spawn (used to play a generate animation on the boss)

## The spawner drives a simple loop:

[Phase start] → cooldown (0.5s) → (while needed)
    → windup (play boss "generate" anim) → spawn one drone → interval cooldown
→ when total spawned AND field is empty → emit "chaseStart" (phase complete)

## BossSpawnerComponent

Owns phase configs and trigger logic

Emits boss animation events (generateDroneStart, chaseStart, spawningPhaseStart, boss:phaseChanged)

Spawns drones via EnemyFactory.createBossSelfDestructDrone(...)

Tracks spawned drones and cleans them up

## trigger
The spawner watches the player’s world X position. When the player’s x >= trigger.x, the corresponding phase starts.

* Add triggers at level build time (Boss level GameArea):
var spawner = boss.getComponent(BossSpawnerComponent.class);
spawner.addSpawnTrigger(new Vector2(20f, 0f)); // phase 0
spawner.addSpawnTrigger(new Vector2(40f, 0f)); // phase 1
spawner.addSpawnTrigger(new Vector2(60f, 0f)); // phase 2

* Reset trigger
spawner.resetTriggers();

## Spawn position (relative to boss)
Spawn positions are currently computed in:
private Vector2 getSpawnPositionAroundBoss(Vector2 bossPos) {
  float offsetX = 4f;
  float offsetY = 0f;
  return bossPos.cpy().add(offsetX, offsetY);
}

## Conclusion
Implement a three-phase spawning system for the boss using BossSpawnerComponent, so that different Self-Destruction Drone variants are spawned per phase with increasing intensity. Each phase is entered when the player crosses predefined spawn triggers (position thresholds) in the boss level. The system must

(1) map each phase to a drone variant and spawn interval

(2) cap concurrent drones per phase

(3) expose telemetry events for level scripting and QA.