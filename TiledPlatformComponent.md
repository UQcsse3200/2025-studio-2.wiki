# Tiled Platforms

## Overview

The platform system has been refactored to support dynamically tiled platforms by tiling the three texture regions: left edge, repeating middle section and a right edge.

This approach provides a flexible way to create level geometry with the given tile set. The new `TiledPlatformComponent` handles all the rendering logic including:
* Assembling the platform from the tileset as mentioned above.
* Special rendering for very narrow platforms.
* Slightly stretching middle tiles to ensure a seamless fit for any width.

## Files

* `core/src/main/com/csse3200/game/rendering/TiledPlatformComponent.java`
* `core/src/main/com/csse3200/game/entities/factories/PlatformFactory.java`

## TiledPlatformComponent

### Purpose
This component is a specialized `RenderComponent` that replaces the generic `TextureRenderComponent` for platforms. It contains the logic to draw a platform of any given size by assembling pre-sliced texture regions.

### Fields
* `leftEdge`: The texture for the leftmost part of the platform.
* `middleTiles`: The repeating middle section texture.
* `rightEdge`: The texture for the rightmost part of the platform.
* `tileAspectRatio`: The width-to-height ratio of a single tile, used in draw calculations.
* `leftEdgeHalf` & `rightEdgeHalf`: The texure regions used for narrow tile rendering, precomputed for performance.

### `draw()` Logic
The `draw()` method is called every frame and performs the following steps:
- Calculates the width of a single tile in world units based on the entity's current height and the tile's aspect ratio.
- **Narrow Platform Logic (< 2 tiles wide):** If the platform is too narrow for separate left, middle, and right sections, it enters a special rendering mode.
  * If the width is less than one tile, it joins the `leftEdgeHalf` and `rightEdgeHalf` textures to form a complete, tiny platform.
  * If the width is between one and two tiles, it draws the `leftEdge` and `rightEdge` and stretches them to meet seamlessly in the middle.
3. **Standard Tiling Logic (>= 2 tiles wide):**
  * Calculates a slightly stretched width for each tile. All tiles when drawn are stretched by that ammount.
  * Draws the `leftEdge` at the start of the platform.
  * Determines how many middle tiles are needed to fill the remaining gap.
  * Draws the required number of middle tiles.
  * Draws the `rightEdge` at the end of the platform.

## PlatformFactory

The factory is now the central point for creating all types of tiled platforms.

### Texture Slicing
Class statically loads the `images/platform.png` texture and slices it into the required `leftEdge`, `middleTiles`, and `rightEdge` `TextureRegion`s. This done only once when the class is loaded for the sake of efficiency.

### Core Creation Method
A new private helper method, `createBasePlatform(float width)`, now handles the creation of all platforms. It creates an entity with `TiledPlatformComponent`, `PhysicsComponent`, and `ColliderComponent`.

## Testing

### Approach
Unit tests use a mocked `SpriteBatch` to verify that the `TiledPlatformComponent` makes the correct `draw()` calls with the expected positions, sizes, and texture regions for various platform scales.

### Test Plan
[[TiledPlatformComponent Test Plan | TiledPlatformComponent Test Plan]]