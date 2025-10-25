# Overview
The  LaserShowerSystem is a modular gameplay mechanic that simulates laser hazard in different game areas. the system consists of:
- `LaserShowerComponent`- Hangles laser trajectory, reflection,collision, damage adn effect.
- `LaserRenderComponent`- Renders laserbeam based on collision points.
- `LaserFactory`- Creates fully functional laser entities with all required components.

The System behaves differently depending on the game area.
- Level 2 – The laser activates according to the player’s jump count.
- Boss Level – The laser spawns automatically every 30 seconds for 2.5 seconds.

# Gameplay Mechanics
## Activation
1. Level 2
- Laser activates when the player performs a set number of jumps.
- Activation logic is handled by `laserShowerChecker(playerPos.x, playerPos.y,3.5f)` in each level class.
2. Boss Level
- A laser shower spawns every 30 seconds and lasts for 2.5 seconds.
- Spawn logic is triggered via `laserShowerChecker(playerPos.x, playerPos.y,2.5f)` in `BossLevelGameArea`.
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
- create() – Initializes pixel texture and retrieves Laser Shower components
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
Entity laser = LaserFactory.createLaserShower(90f);
ServiceLocator.getEntityService().register(laser);
laser.getEvents().trigger("shootLaser");
```

# Game Loop integration
```java
@Override
    public void render(float delta) {
        if (!paused) {
            // Update camera position to follow player
            updateCameraFollow();

            physicsEngine.update();
            ServiceLocator.getEntityService().update();

            Entity player = gameArea.getPlayer();
            if (player != null) {
                // Continuously track player's current position (similar to PlayerActions)
                Vector2 playerPos = player.getPosition().cpy(); // copy ensures immutability

                if (Gdx.input.isKeyJustPressed(Input.Keys.SPACE)) {
                    jumpCount++;
                    // Trigger laser shower based on jump count for each level
                    if (gameArea instanceof LevelTwoGameArea levelTwoArea && jumpCount == 20) {
                        levelTwoArea.laserShowerChecker(playerPos.x, playerPos.y,3.5f);
                        jumpCount = 0;
                    }
                }
                // Boss-level laser logic
                if (gameArea instanceof BossLevelGameArea bossLevel) {
                    Vector2 currentPlayerPos = player.getPosition().cpy();
                    if (currentPlayerPos.x < 62f) { // skip laser when player is beyond x = 61
                        laserTimer += delta;
                        if (laserTimer >= 30f) {
                            bossLevel.laserShowerChecker(playerPos.x, playerPos.y,2.5f);// spawn lasers
                            laserTimer = 0f; // reset timer
                        }
                    }else{
                        laserTimer=0f;
                    }
                }
            }
        }
        renderer.render(lightingEngine);  // new render flow used to render lights in the game screen only.
    }
```

## key Points
- Updates physics engine and entity system every frame.
- Checks player input for jump-based laser activation.
- Automatically spawns lasers in Boss level every 30 seconds.
- Renders lighting effects separately for better performance and visuals.

## Demo

### BossLevelGameArea - for recording purpose, timer is set to 10f
https://github.com/user-attachments/assets/7111a48e-9fd1-45b5-a897-648d21f1334d

### LeveltwoGameArea - for recording purpose, jump count is set to 5f
https://github.com/user-attachments/assets/050a1506-6ac8-4ed7-b4ac-4905c9262048

## Class Diagram
<img width="1045" height="817" alt="image" src="https://github.com/user-attachments/assets/fa649a52-9082-4513-9dbd-8e057c2f9cab" />
### Sequence diagram
<img width="1371" height="844" alt="Screenshot 2025-10-25 125658" src="https://github.com/user-attachments/assets/41e88c04-7f49-463c-b510-c31103d288b7" />




