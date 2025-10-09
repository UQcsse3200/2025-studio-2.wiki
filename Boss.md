# Overview

Dr. Gordon Freeman is the final boss entity, implemented as an AI-driven enemy with camera-fixed positioning and multi-phase attack patterns. The boss operates as a composite entity built upon the base enemy framework, extending it with specialised components for drone spawn management, positional anchoring, and instant-kill mechanics.

**Related:**  

Boss Enemy Creation #173 (https://github.com/UQcsse3200/2025-studio-2/issues/173)

Enemy Boss Type - Dr. Gordon Freeman #198 (https://github.com/UQcsse3200/2025-studio-2/issues/198)

## Implementation
Boss creation is handled in `EnemyFactory.createBoss()`. This method builds upon the shared base entity defined in `EnemyFactory.createBaseEnemy()`, which provides the core physics, movement, collider, hitbox, and AI task infrastructure.

`public static Entity createBoss(Entity target, Vector2 spawnPos) { ... }`

The Boss adds several key components on top of the base enemy:
* `BossAnchorComponent` to lock its position to the left side of the camera.
* `BossSpawnerComponent` to manage the spawning of self-destruct drones based on player position triggers.
* `BossTouchKillComponent` to instantly defeat the player on collision, triggering a black hole effect.
* `CombatStatsComponent` with significantly higher health and damage values.
* `BossAnimationController` to handle complex animation states (Chase, Laser, Generate Drone, Touch Kill).
* `BossLaserAttackComponent` to shoot a laser and deal damage to the target.

## Task and Priorities

The Boss's core behaviour is a persistent `ChaseTask`, but the mechanics are driven by the added components:

`BossAnchorComponent`: Overrides standard AI movement, pinning the boss to the camera.

`BossSpawnerComponent`: Manages the drone spawning lifecycle (Idle -> Triggered -> Spawning -> Cooldown).

`BossTouchKillComponent`: Listens for collisions and triggers the instant-kill sequence.

`BossLaserAttackComponent`: Manages the laser attack with a three-second Cooldown.

## Expected Behaviour
The boss operates through several systems:
* Persistent Chase & Camera Lock: The boss is always active and moves in sync with the camera on the Y-axis, maintaining a fixed position on the left side of the screen.
* Trigger-Based Drone Spawning:
* * Idle: The boss lies in wait.
* * Trigger: The player's X position reaches a predefined trigger point in the level.
* * Spawning Phase: The boss enters a spawning state, summoning up to 3 self-destruct drones at a configured interval. The "`generateDroneStart"` animation event is triggered.
* Cooldown/Completion: After the maximum drones are spawned for that phase, the system resets, waiting for the next trigger.
* Touch Death: If the player collides with the boss, a black hole is created at the point of contact. The player is disabled and, after a 1.5-second delay, receives lethal damage.
* Laser Attacks: The boss will periodically use ranged laser attacks, aimed at the player's current position (configurable cooldown).

## Design
Behaviour | Animation State | Visual Effect
-- | -- | --
Idle/Chase | boss_chase | (Insert)
Touch Kill | boss_touch_kill | (Insert Black Hole)
Laser Shoot | boss_laser | (Insert Laser)
Generate Drone | boss_generate_drone | (Insert)

## **Design Example**

- **Idle:**

![Image](https://github.com/user-attachments/assets/792b2659-7e5b-4446-b767-25f4ff8427b6)

- **Chase:**

![Image](https://github.com/user-attachments/assets/6c49bc55-251b-4eac-a171-931a88bf3a08)

- **Touch Kill:**

![Image](https://github.com/user-attachments/assets/95776d6a-0ffa-470f-bd51-2b65711970ba)

- **Laser Shoot:**

![Image](https://github.com/user-attachments/assets/28aaed63-e049-4cf4-8400-6f7ee89b6af0)

- **Generate Drone:**

![Image](https://github.com/user-attachments/assets/cffcaec7-7860-4724-bf4d-1d3920dcefbe)

- **Black Hole Effect:**

![Image](https://github.com/user-attachments/assets/adea7b58-96a0-4051-897c-f8fb6bb3ac37)

## Example Usage
Spawn the boss in the boss level game area. Drone spawning is automatically managed by the `BossSpawnerComponent` based on the provided triggers.
```// In BossLevel game area
public void spawnBoss() {
    Vector2 p(int x, int y) return terrain.tileToWorldPosition(new GridPoint2(x, y));

    Entity boss = EnemyFactory.createBoss(player, p(5, 8));

    // Define player X positions that will trigger drone spawns
    List<Vector2> spawnTriggers = Arrays.asList(
        new Vector2(15f, 0),  // Spawn phase 1 when player.x >= 15
        new Vector2(30f, 0),  // Spawn phase 2 when player.x >= 30
        new Vector2(45f, 0)   // Spawn phase 3 when player.x >= 45
    );
    
    // Add the spawner component with triggers and a 4-second spawn interval
    boss.addComponent(new BossSpawnerComponent(spawnTriggers, 4.0f));

    spawnEntityAt(boss, new GridPoint2(5, 8), true, true);

```
Check the boss's collider and instantly kill if the player's physics layer is touched. Then create a black hole effect to terminate the player's life.


```
private void onCollisionStart(Fixture me, Fixture other) {
    if (hitboxComponent.getFixture() != me) {
      // Not triggered by hitbox, ignore
      return;
    }

    if (!PhysicsLayer.contains(targetLayer, other.getFilterData().categoryBits)) {
      // Doesn't match our target layer, ignore
      return;
    }

    // Try to attack target.
    Entity target = ((BodyUserData) other.getBody().getUserData()).entity;
    CombatStatsComponent targetStats = target.getComponent(CombatStatsComponent.class);

    entity.getEvents().trigger("touchKillStart");
    createBlackHole();
    target.setEnabled(false);

    if (targetStats != null) {
      Timer.schedule(new Timer.Task() {
        @Override public void run() {
          targetStats.hit(combatStats);
        }
      }, 1.5f);
    }
  }

private void createBlackHole() {
    EntityService entityService = ServiceLocator.getEntityService();
    if (entityService == null) {
      return;
    }

    try {
      final Vector2 pos = entity.getCenterPosition().cpy();
      final float r = 20f;

      Entity blackhole = ExplosionFactory.createBlackHole(pos, r);
      if (blackhole != null) {
        entityService.register(blackhole);

        Timer.schedule(new Timer.Task() {
          @Override public void run() {
            if (blackhole != null) {
              blackhole.dispose();
            }
          }
        }, 5f);
      }
    } catch (Exception e) {
    }
  }
```

Detected the player's position and shot a laser to that position; the laser deals damage and knocks back the target for a bit.
```
private void spawnBossLaser() {
        Vector2 bossPosition = entity.getCenterPosition().cpy();
        Vector2 playerPosition = target.getCenterPosition().cpy();
        // Calculate the angle from boss to player
        Vector2 direction = playerPosition.sub(bossPosition);
        float angleRadians = direction.angleRad();
        float angleDegrees = direction.angleDeg();
        entity.getEvents().trigger("shootLaserStart");

        Timer.schedule(new Timer.Task() {
            @Override
            public void run() {
                Entity laser = BossLaserFactory.createBossLaser(target,angleDegrees-10f);
                laser.setScale(7f,500f);
                laser.setPosition(bossPosition.x+0.8f, bossPosition.y+0.5f);
                ServiceLocator.getEntityService().register(laser);

                Timer.schedule(new Timer.Task() {
                    @Override
                    public void run() {
                        laser.dispose();
                    }
                }, 1f);
            }
        }, 0.8f);
    }
```

