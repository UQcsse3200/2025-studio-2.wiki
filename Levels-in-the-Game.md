## Overview
Levels define the playable game areas, each with its own layout, hazards, and traversal mechanics.  
They are built according to the approved level design documents and serve as the foundation for adding team‑specific gameplay elements.

<img width="1902" height="876" alt="image" src="https://github.com/user-attachments/assets/96776f4e-ac43-4f32-8d68-25ff894bdff7" />


---

## Level One

### Purpose
First playable level of the game, introducing core traversal mechanics and hazards.

### Key Features
- **Volatile Platforms** – disappear after a set time when stepped on, then respawn.
- **Death Zones** – invisible kill areas in pits; reset the player on contact.
- **Walls** – vertical static obstacles (future‑proofed for wall‑specific mechanics like sliding).
- **Repeating Textures** – tiled platform textures to avoid stretching.
- **Template Game Area** – base file for creating new game areas with streamlined terrain generation.

### Flow
- Player starts at ground level.
- Traverses platforms and hazards to reach the top door.
- Door triggers a cutscene, then transitions to SprintOneGameArea.
- No backtracking between levels.

### Physics & Rendering
- Platforms: `StaticBody` or `KinematicBody` depending on type.
- Colliders: `PhysicsLayer.OBSTACLE`.
- Textures: `images/platform.png` (tiled).

See also: [Level One: Redesign](https://github.com/UQcsse3200/2025-studio-2/wiki/Level-One%3A-Redesign)

---

## Level Two

### Purpose
Second playable level, providing a base structure for further gameplay additions.

### Key Features
- Empty base layout with core terrain.
- Cleaned up redundant code and unused imports.
- Streamlined `switchArea` logic in `MainGameScreenArea` to unify level transitions.

### Flow
- Level 1 → Cutscene 1 → Level 2 → Cutscene 2 → SprintOneGameArea → Level 2 (loop).
- Cutscenes mitigate known player movement lock bug between levels.

---

## Level Three

### Purpose  
Third playable level of the game. Focused on **timing and puzzle mechanics** rather than classic platforming. Designed as a **vertical ascent** that prepares the player for the upcoming boss encounter by testing spatial awareness, timing precision, and trigger-based puzzles.  

### Key Features  
- **Vertical Layout** – level flow is upward rather than horizontal, emphasizing climbing and timing.  
- **Pressure Plate Puzzles** – plates linked to platforms and collectables; players must activate to get key so as to progress.  
- **Timed Moving Platforms** – horizontal paths with defined `speed` and `range`, requiring precise toggle on and off.  
- **Hidden/Triggered Collectables** – upgrades and keys revealed only when puzzle conditions are met.  
- **Transition Doors with `levelId`** – leads directly toward the boss arena; progression gates ensure the player cannot skip puzzle sections.  
- **Enemy Interference** – patrolling drones positioned to disrupt puzzle solving and platform timing.  

### Flow  
1. **Spawn** – player enters at the base of the vertical play.  
2. **Early Section** – pressure plates reveal hidden key collectables; the player must figure out how to place a box on a moving pressure plate to progress.  
3. **Mid Section** – moving platforms and drones force the player to balance combat with precise timing.  
4. **Laser Chamber** – player must manipulate platforms to redirect beams and unlock the hidden jetpack to continue climbing.  
5. **Upper Section** – enemies patrol narrow paths; the player must avoid them and press a button to shut off a blocking laser barrier.  
6. **Exit** – reaching the top transition door triggers a `doorEntered` event that loads the boss entry level via `switchArea(levelId, player)`.  
  
### Testing Notes  
- Testing deferred to next sprint due to resource constraints.  
- Priority checks:  
  - Plate ↔ platform/collectable linking logic.  
  - Timed movement of platforms.  
  - Door transition to boss level.  
  - Balance of puzzle timing vs. combat difficulty.  

**See also:**  
- [Spawner System](Spawner-System)  
- [DoorComponent](DoorComponent)  

---

## Boss Level

### Purpose
A boss chase, combining very difficult platforming with outrunning a boss.

### Key Features
- Initial drop section involves accurate timing to avoid bats and the death zone and make it down
- Timed button puzzle triggers removal of path-blocking lasers
- Lasers and reflector box are implemented in precision-based section
- Large button at end of level triggers (for now) Level 1 cutscene and transition back to Level 2

### Flow
- Drop down while avoiding bats
- (Optional) Land on volatile platform, but jump off quickly to avoid falling in death pit
- Go down into lower area
- Boss pauses movement and spawns bomber drones
- Solve timed button puzzle to turn off lasers before bomber drones destroy floor
- Platform directly to exit or take moving platform up and traverse difficult bat-filled path to gap in gate
- Pick up reflector box and use it to make it through the laser maze
- Press comically large button to end game and win.

See also: [Boss Level](https://github.com/UQcsse3200/2025-studio-2/wiki/Boss-Level)

---

## Known Issues (from PR reviews)
- Player can stick to the left edge of platforms and lose jump ability.
- Player moves slowly when riding upward‑moving platforms (gravity vs. platform velocity).
- Player direction lock when entering another game area (partially mitigated by cutscenes).
- Some player assets fail to load on direct level transitions (load correctly after death/reset).

---

## Development Notes
- Use the **Template Game Area** for new levels to avoid bloating `TerrainFactory`.
- Adjust `CameraComponent.zoom` for development navigation (reset to `1f` before commit).
- `JUMP_IMPULSE_FACTOR` in `PlayerActions` can be tuned for gameplay feel.

---

## Level Architecture
All levels extend the `GameArea` base class and follow a similar lifecycle:
1. **create()** – Sets up terrain, entities, and environment.
2. **spawnEntityAt()** – Places entities at specific coordinates.
3. **registerEventListeners()** – Hooks into game events (e.g., cutscenes, triggers).
4. **dispose()** – Cleans up resources when switching areas.
---
### Common Components
- **PlatformFactory** – Creates static, moving, button-triggered, and volatile platforms.
- **TerrainFactory** – Generates tiled terrain from texture regions.
- **CutsceneManager** – Handles cutscene playback between levels.
- **MainGameScreenArea.switchArea()** – Central method for transitioning between levels.

---
### Game Area Screenshots (Temporary Feature)
This is a temporary implementation in the `Renderer` constructor that allows developers to capture screenshots for documenting specific sections or entire game areas. This feature uses the OrthographicCamera to take screenshots.

The code is commented out by default to avoid interfering with normal gameplay but can be temporarily uncommented in a local environment to zoom out and capture the desired area.  The zoom value can also be modified.

These lines should be removed from the production code before the final sprint.

```java
  public Renderer(CameraComponent camera) {
    SpriteBatch spriteBatch = new SpriteBatch();
    DebugRenderer debugRenderer = new DebugRenderer();
    debugRenderer.setActive(false);

    init(
        camera,
        GAME_SCREEN_WIDTH,
        spriteBatch,
        new Stage(new ScreenViewport(), spriteBatch),
        ServiceLocator.getRenderService(),
        debugRenderer);

    /* TODO: Remove prior to production
    Temporary zoom adjustment for whole-level screenshots.  Meant for development/debugging only.
    */
//     OrthographicCamera screenshotCamera = (OrthographicCamera) this.camera.getCamera();
//     screenshotCamera.zoom = 5f;
  }
```
---
## Related Files
- `core/src/main/java/com/csse3200/game/areas/LevelOneGameArea.java`
- `core/src/main/java/com/csse3200/game/areas/LevelTwoGameArea.java`
- `core/src/main/java/com/csse3200/game/areas/LevelThreeGameArea.java`
- `core/src/main/java/com/csse3200/game/areas/TemplateGameArea.java`
- `core/src/main/java/com/csse3200/game/areas/BossLevelGameArea.java`
- `core/src/main/java/com/csse3200/game/entities/factories/PlatformFactory.java`

## Low Fidelity Level sketches
### Level One Sketch
![IMG_3345](https://github.com/user-attachments/assets/f52eb39d-d12c-4a28-ab4c-97521c8d3866)
### Level Two Sketch
![IMG_3346](https://github.com/user-attachments/assets/8fa9dfcf-093d-44a1-a206-a8bcbff5f12d)
### Boss Level Sketch
<img width="1673" height="1168" alt="image" src="https://github.com/user-attachments/assets/4991c17f-ec9b-42ef-b605-b33fadbb439d" />


All Designs were altered slightly from when they were designed to when they were implemented as some teams changed their ideas as they implemented certain section. However, these are the earliest designs for the levels
