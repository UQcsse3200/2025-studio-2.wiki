# Overview
The  LaserShowerSystem is a modular gameplay mechanic that simulates laser hazard in different game areas. the system consists of:
- `LaserShowerComponent`- Hangles laser trajectory, reflection,collision, damage adn effect.
- `LaserRenderComponent`- Renders laserbeam based on collision points.
- `LaserFactory`- Creates fully functional laser entities with all required components.

The System behaves differently depending on the game area.
- Level 1 & Level 2 – The laser activates according to the player’s jump count.
- Boss Level – The laser spawns automatically every 50 seconds for 5 seconds.

# Gameplay Mechanics
## Activation
1. Level 1 & Level 2
- Laser activates when the player performs a set number of jumps.
- Activation logic is handled by `laserShowerChecker(delta)` in each level class.
2. Boss Level
- A laser shower spawns every 50 seconds and lasts for 5 seconds.
- Spawn logic is triggered via `spawnLaserShower()` in `BossLevelGameArea`.
##Player Interaction
If the player comes into contact with a laser:
- Health is reduced by 2 hearts (or 20 health points).
- Knockback may also be applied based on the laser hit direction.

# LaserShowerComponent
## KeyFeatures
- Max rebounds: 8
- Max distance: 50 units
- Reflects off LASER_REFLECTOR surfaces.
- Stops on hitting obstacles or laser detectors.
- Deals damage to players and applies knockback.
- Triggers events for visual/audio effects.
- Supports dynamic lighting for laser impact points.
- Plays laser sound (laserShower.mp3) with fade-out effect.
## Events
- shootLaser: Activate the laser.
- laserOff: Deactivate the laser.
- laserHit: Triggered when a reflector is hit.
- updateDetection": Triggered for laser detectors.
## Public Methods
- LaserShowerComponent(): Default constructor.
- LaserShowerComponent(float dir): Constructor with initial laser angle.
- void fireLaser(): Calculates and updates laser trajectory, rebounds, and collisions.
- List<Vector2> getPositions(): Returns collision points for rendering.
- void dispose(): Cleans up resources and impact light entity.

# LaserRenderComponent
## Purpose
Renders lasers in the world, with glow and core beam effects. Works with either LaserShowerComponent or LaserEmitterComponent.
## Key Features
- Core beam thickness: 0.05f
- Glow: 4 steps with alpha blending (0.35 max)
- Draws a stretched pixel texture along the laser path
- Uses additive blending for glow effects
- Retrieves collision points from attached LaserShowerComponent
## Methods
- create() – Initializes pixel texture and retrieves emitter components
- draw(SpriteBatch batch) – Draws laser core and glow for each segment between collision points
- dispose() – Cleans up pixel texture

# LaserFactory
## Purpose
Provides static methods to create complete laser entities ready for spawning. Each entity includes all necessary components for laser behavior, damage, rendering, and lighting.

## LaserEntityFeatures
- Laser animations: laser-on, laser-off, laser-turning-on, laser-turning-off.
- Cone light for visual glow.
- Damage: 2 hearts per hit.
- Fully integrated with LaserShowerComponent for physics and reflections.
## Usage Example
``` java
Entity laser = LaserFactory.createLaserEmitter(90f);
ServiceLocator.getEntityService().register(laser);
laser.getEvents().trigger("shootLaser");
```

# Game Loop integration
```java
public void render(float delta) {
    if (!paused) {
      // Update camera position to follow player
      updateCameraFollow();

          physicsEngine.update();
          ServiceLocator.getEntityService().update();
          if (Gdx.input.isKeyJustPressed(Input.Keys.SPACE)) {
              jumpCount++;
              if (gameArea instanceof LevelOneGameArea levelOneArea && jumpCount == 30) {
                  levelOneArea.laserShowerChecker(delta);  //call laserShowerChecker when game Area id Level 1 and when jump count is 30
                  jumpCount = 0;
              }else if (gameArea instanceof LevelTwoGameArea levelTwoArea&& jumpCount == 20) {
                  levelTwoArea.laserShowerChecker(delta);  //call laserShowerChecker when game Area id Level 2 and when jump count is 20

                  jumpCount = 0;
              }
          }
          laserTimer += delta;

          // Check if 50 seconds have passed
          if (laserTimer >= 50f) {
              if (gameArea instanceof BossLevelGameArea bossLevel) {
                  bossLevel.spawnLaserShower(); // spawn lasers
              }
              laserTimer = 0f; // reset timer
          }

      }
      renderer.render(lightingEngine);  // new render flow used to render lights in the game screen only.
  }
```

## key Points
- Updates physics engine and entity system every frame.
- Checks player input for jump-based laser activation.
- Automatically spawns lasers in Boss level every 50 seconds.
- Renders lighting effects separately for better performance and visuals.

## Demo

### BossLevelGameArea - for recording purpose, timer is set to 10f
https://github.com/user-attachments/assets/138c3c8d-b5c7-4ed9-ab24-c6d2270a047b

### LevelOneGameArea - for recording purpose, jump count is set to 10
https://github.com/user-attachments/assets/001d1d44-159d-4257-92eb-7b365bc1a28a

## Class Diagram
<img width="1709" height="828" alt="image" src="https://github.com/user-attachments/assets/7fb9edea-7f96-4754-9d18-748768432eef" />




