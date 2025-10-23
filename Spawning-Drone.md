Boss Spawning component via EnemyFactory.createBossSelfDestructDrone(...)
input: Entity target, Vector2 spawnPos, DroneVariant variant
output: a selfdestruction drone with configged animation(atlasPath) and speed

* the Boss selfdestruction drone based on selfdestruction drone without teleport and cooldown AI. It can only chase and bomb.
## drone variate
* SCOUT   // tiny, low speed
* CHASER  // regular, middle speed
* BRUTAL   // high speed
They use same entity with different atlas file and other config.

* Noticed: to fit the design of boss level world, we only use two phases: Chaser and Brutal by set the Scout trigger x same as Chaser to skip first phase.

## to config the spawning drone:
1. go to BoosSpawnerComponent.initDefaultPhaseConfigs
e.g
// Phase 0：Scouting (slow, few, long intervals, short pre-swings)
		phaseConfigs.add(new PhaseConfig(
				EnemyFactory.DroneVariant.SCOUT,
				1.5f, // spawnInterval
				1,    // maxConcurrent
				1,    // totalToSpawn
				1.4f  // windup
		));
2. to control the animation(atalas file and frame duration):
EnemyFactory.createBossSelfDestructDrone(Entity target, Vector2 spawnPos, DroneVariant variant)

# BRUTAL drone design (phase 3)
* float
<img width="512" height="512" alt="float" src="https://github.com/user-attachments/assets/2da953a2-8b3c-49af-a58c-97228438707f" />

* angry_float
<img width="512" height="512" alt="angry_float" src="https://github.com/user-attachments/assets/fefe0c71-1553-495f-a59a-3ea856deae6b" />

* float
<img width="512" height="512" alt="float" src="https://github.com/user-attachments/assets/5ef29ec4-7f69-4fcf-9399-19f192998b46" />
