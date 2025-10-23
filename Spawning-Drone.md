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

![float](https://github.com/user-attachments/assets/95292c11-4e5a-48b6-b9bd-142e54d85a6a)


* angry_float

![angry_float](https://github.com/user-attachments/assets/157f85bb-dfaf-4a72-bb42-11588a18f794)

* Bomb_effect

![bomb_effect](https://github.com/user-attachments/assets/36985b59-89a8-41e9-9624-66f2e22f624a)

