# Welcome to the game-engine wiki!
You can use the navigation bar on the right to find the page you're looking for.

**A recommended starting place is [Getting Started](Getting-Started).**

## Game Engine Links:
* Entities and Components
  * [Entity Component System (ECS)](Entity-Component-System-(ECS))
  * [Entities](Entities)
  * [Components](Components)
  * [Configuring Entities](Configuring-Entities)
  * [Events](Event-System)
* [Service Locator](Service-Locator)
* [Loading Resources](Loading-Resources): Batch loading game resources through the Resource Service.
* [Logging](Logging): 
* [Unit Testing](Unit-Testing)
* [[Debug Terminal | Debug Terminal]]
  * [[Debug Terminal Test Plan | Debug Terminal Test Plan]]
  * [[Terminal Snippets | Terminal Snippets]]
* Input Handling
  * [Input Handling Overview](Input-Handling-Overview)
  * [Using the Input System](Using-the-Input-System)
  * [Handling User Keybinds](Handling-User-Keybinds)
* [UI](UI): Rendering UI elements on the game screen.
  * [Tooltip System](Tooltip-System)
  * [Prompts](Prompts)
  * [Hover Effects](https://github.com/UQcsse3200/2025-studio-2/wiki/Hover-Logic)
  * [Settings Tab](Settings-Tab)
  * [Map System](https://github.com/UQcsse3200/2025-studio-2/wiki/Map-System)
  * [Pause Menu](Pause-Menu)
    * [[PixelPerfectPlacer | PixelPerfectPlacer]]
      * [[PixelPerfectPlacer Test Plan | PixelPerfectPlacer Test Plan]]
  * [Parallax Background System](Parallax-Background-System) 
* [Animations](Animations): Adding animations to entities.
* Audio
  * [Playing Audio](Playing-Audio): Playing audio
  * [Audio Settings](Audio-Settings): Audio-related settings
* [AI](AI): Adding AI to entities.
* [Physics](Physics): The physics Engine.
* Game Screens and Areas
  * [Game Screens](Game-Screens)
  * [Game Area](Game-Areas)
* [Terrain](Terrain)
* [Concurrency & Threading](Concurrency-&-Threading): General-purpose multi-threading through the Job System.
* [Settings](Settings): The Settings Screen.
* [Tutorial Screen](Tutorial-Screen): The tutorial screen.

## Puzzles:
* Entities and Components
  * [Buttons](Buttons)
      * [Timed Puzzle Buttons](Timed-Puzzle-Buttons)
  * [Boxes](Boxes)
  * [Doors](Doors)
  * [Collectables](Collectables)
  * [Security Cameras](Security-Cameras)
  * [Bats](Bats)
  * [Pressure Plates](Pressure-Plates)
  * [Bat Cave (Level One Game Area)](Bat-Cave)
  * [Moving Traps (Level Two Game Area)](Moving-Traps-(Level-2-Game-Area))
  * [[Lasers! | Lasers!]]


* Test Plans
  * [Buttons Test Plan](Buttons-Test-Plan)
  * [Boxes Test Plan](Boxes-Test-Plan)
  * [Doors Test Plan](Doors-Test-Plan)
  * [Keys Test Plan](Keys-Test-Plan)
  * [Collectables Test Plan](Collectables-Test-Plan)
  * [Security Camera Test Plan](Security-Cameras-Test-Plan)
  * [Pressure Plates Test Plan](Pressure-Plates-Test-Plan)
  * [[Lasers Test Plan | Lasers Test Plan]]

## Platforms:
* Entities and Components
  * [Platforms](Platforms)
    - Static Platform Componenet
    - Dynamic Platform Component
    - Button Triggered Platform Component
    - [Volatile Platforms](Volatile-Platforms)
* Test Plans
  * [Platform Test Plans](https://github.com/UQcsse3200/2025-studio-2/wiki/Platforms-Test-Plan) 
    - Moving Platform 
    - Button Triggered Platform
    - [Volatile Platforms Test Plan](Volatile-Platforms-Test-Plan)

* [Floors](Floor-System)

## Walls:
* Entities and Components
  * [Walls](Walls) 
* Test Plans
  * [Wall Test Plan](Wall-Test-Plans) 

## Player:
* Entities and Components
  * [Inventory](Inventory)
  * [Upgrades](https://github.com/UQcsse3200/2025-studio-2/wiki/Upgrades)
  * [Objectives](https://github.com/UQcsse3200/2025-studio-2/wiki/Objectives)

* Action Scope
  * [Movement](https://github.com/UQcsse3200/2025-studio-2/wiki/Movement)
  * [Interact](https://github.com/UQcsse3200/2025-studio-2/wiki/Player-Interaction)
  * [Advanced Movement](https://github.com/UQcsse3200/2025-studio-2/wiki/Advanced-Movement)
  * [Movement Animations](https://github.com/UQcsse3200/2025-studio-2/wiki/Player-Movement-Animations)
  * [Player Movement Upgrades](https://github.com/UQcsse3200/2025-studio-2/wiki/Player-Movement-Upgrades)


* Test Plans
  * [Player Actions Test Plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Player-Actions-Test-Plan)
  * [Player Animations Test Plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Player-Animations-Test-Plan)
  * [Inventory Test Plan](Inventory-Test-Plan)
  * [Player Upgrades Test Plan](Upgrades-Test-Plan)

## Lighting
* [[Lighting System | Lighting-System]]
* Components
  * [[Cone Light | Cone-Light-Component]]
  * [[Cone Detector | Cone-Detector-Component]]
* [[Light Factory | Light-Factory]]
* Test Plans
  * [[Lighting Engine Test Plan | Lighting-Engine-Test-Plan]]
  * [[Light Entities Test Plan | Lighting-Entities-Test-Plan]]

## Enemies
* [[Enemy Variants | Enemy Variants]]
* [Enemy Advanced Animations design](https://github.com/UQcsse3200/2025-studio-2/wiki/Enemy-Advanced-Animations-design)
* AI Behaviour (Tasks and Activation)
    * [[Activation | Enemy Activation System]]
    * [[Patrol | Enemy Patrol Behaviour]]
    * [[Chase | Enemy Chase Behaviour]]
    * [[Cooldown | Enemy Cooldown Behaviour]]
* [[Boss | Boss]]
* Enemy Attack Behaviour
    * [[Bomber AI | Bomber AI & Bombing System]]
    * [[Projectiles & Explosions | Projectiles & Explosions]]
    * [Self Destruction](https://github.com/UQcsse3200/2025-studio-2/wiki/Enemy-Drone-Self-Destruction-System)
* Enemy Spawning Behaviour
    * [[Three-phase boss drone spawner]]
    * [[Spawning Drone]]

* Test Plans
    * [[Drone Entities Test Plan | Drone Entities Test Plan]]
    * [[Enemy AI Behaviour Test Plan | Enemy AI Behaviour Test Plan]]
    * [[Projectiles Explosions Test Plan | Projectiles and Explosions Test Plan]]
    * [[BossSpawnerComponent Test Plan | BossSpawnerComponent Test Plan]]
## Cutscenes
* [[Writing script files | Cutscene Scripts]]
* [[Cutscene Areas | Cutscene Areas]]
* [[Cutscene Testing Plan | Cutscene Testing Plan]]
* [Death Screen](Death-Screen)

## World
* [Entity Spawner System](Entity-Spawner-System)
* [Levels in the game](Levels-in-the-Game)
* [Level Two - The Lab](https://github.com/UQcsse3200/2025-studio-2/wiki/Level-Two-%E2%80%90-The-Lab)
* [Sound Effects](Sound-Effects)
* Entities and Components
    * [DeathZones](Death-Zones)
    * [Ladders](https://github.com/UQcsse3200/2025-studio-2/wiki/Ladders)
    * [Signposts](Signposts)

* Test Plans
    * [DeathZone Test Plan](Death-Zone-Test-Plan)
    * [Ladders test plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Ladders-test-plan)
    * [Signposts Test Plan](Signposts-Test-Plan)
    * [Entity Spawner System Test Plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Entity-Spawner-System/Entity-Spawner-System-Test-Plan)

## Codex System
* [[Writing Codex Entries | Writing Codex Entries]]
* Services
    * [[Codex Service | Codex Service]]
* Entities
    * [[Codex Terminal Entity | Codex Terminal Entity]]
* Components
    * [[Codex Terminal Component | Codex Terminal Component]]
* [[Codex System Testing Plan | Codex System Testing Plan]]
* [[Codex System UML Diagram | Codex System UML Diagram]]

## Utilities
* Features
  * [Statistics](https://github.com/UQcsse3200/2025-studio-2/wiki/Statistics)
  * [Leaderboard](https://github.com/UQcsse3200/2025-studio-2/wiki/Leaderboard)

* Test Plans
  * [Statistics Test Plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Statistics-Test-Plan)
  * [Leaderboard Test Plan](https://github.com/UQcsse3200/2025-studio-2/wiki/Leaderboard-Test-Plan)