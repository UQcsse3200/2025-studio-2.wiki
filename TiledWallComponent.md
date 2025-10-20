## Overview

The `TiledWallComponent` is a `RenderComponent` designed to create vertically tiled walls of any height. It uses two texture regions, namely: `topTile` for the upper edge and a repeating `middleTile` for the body of the wall.

##  Features
* **Distinct Top and Middle Tiles**
* **Dynamic Tiling**

## 3. How It Works

The rendering logic executes in the following sequence each frame:

1. **Calculate Top Tile Height**: The required height for the `topTile` is calculated based on the entity's current width.
2. **Calculate Middle Tiles**: The component determines how many `middleTile` are needed to fill the remaining space.
3. **Stretch and Draw**: The remaining height is divided equally among the `N` middle tiles.
5. **Draw Top Tile**: Finally, the `topTile` is drawn in the reserved space at the very top of the entity. Top tile is *NOT* stretched

**Edge Case:** If the entity's total height is less than the calculated height of the `middleTile`, nothing will be drawn.

## How to Use

Use the WallFactory to create a Tiled wall. Read more on the [Walls Wiki page](./Walls)
**Example Usage in a `GameArea`:**

## Test Plan
[TestPlan](./TiledWallComponent-Test-Plan)
