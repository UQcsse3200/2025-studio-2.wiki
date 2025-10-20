## Overview
The **Wall** is a static, non‑tiled obstacle entity used to define impassable areas in the game world. Walls are designed to block player and enemy movement, shape the playable area, and create tactical spaces for puzzles, combat, and exploration.

## Purpose in Gameplay
- Prevents players and enemies from entering restricted areas.
- Shapes the flow of movement in levels.
- Creates cover and choke points for combat encounters.
- Supports puzzle mechanics by forcing specific movement paths.

## Components Used
- **`WallComponent`** – Defines the wall’s behaviour and ensures it remains static and passive.
- **`PhysicsComponent`** – Configured as a static body to enable collision detection without movement.
- **Collision Layer Configuration** – Ensures the wall interacts correctly with players, enemies, and other entities.
- **TiledWallComponent** – (For tiled walls) Renders the wall by vertically stacking a middleTile texture and ending with a topTile.
- **TextureRenderComponent** – (For untiled walls) Renders a single texture stretched to fit the entity's dimensions.

## Creation and Types

Walls are created using methods in the `WallFactory`. Two types are available, each suited for different visual requirements. Regardless of type, all walls are static, impassable obstacles.

### Static Wall (`ObstacleFactory.createWall()`)
This method creates a simple, non-tiled wall.
* **Visuals**: Renders a single texture that is stretched to fill the entity's width and height.
* **Use Case**: Suitable for simple rectangular barriers, placeholders.

### Tiled Wall (`WallFactory.createTiledWall()`)
* **Visuals**: Constructs the wall by dynamically tiled wall.
* **Use Case**: Ideal for wider walls when `Static Wall`'s texture starts to look too big.

## Behaviour and Interactions
- **Static Positioning**: Once placed, walls do not move or animate.
- **Collision Blocking**: Prevents entities in relevant collision layers (e.g., player, enemy) from passing through.
- **Event Immunity**: Ignores unrelated game events such as `"activatePlatform"` or `"deactivatePlatform"`.
- **Integration with Map System**: Can be placed manually in level design or procedurally generated.

## Integration with Other Systems
- **Player Team**: Ensures collision handling prevents players from walking through walls.
- **Enemy Team**: Ensures AI pathfinding respects wall boundaries.
- **Map System**: Supports placement in both static and dynamic maps.

## Future Improvements
- Destructible wall variants for combat scenarios.
- Interactive walls that can be toggled or moved via puzzle mechanics.
- Visual variety through different wall textures and materials.
