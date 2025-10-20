# Test Plan

## Overview
This plan outlines the test plan for the `TiledWallComponent`. The tests are designed to verify the correctness of the component's rendering logic, ensuring it draws the correct tiles in the correct order and with the correct dimensions based on the parent entity's scale.

## Strategy
* **Unit Testing Framework:** JUnit with the Mockito extension for creating mocks and spies.
* **Mocking:**
  * `SpriteBatch` is mocked to intercept and verify draw calls.
  * `Texture` is mocked, and `TextureRegion` objects are spied upon to track which specific tile is being used in each draw call.
* **Tests will verify:**
  * The correct `TextureRegion` is used for each part of the wall.
  * The number of draw calls for each tile type is correct.
  * The position, size, and order of draw calls are correct.
  * The component handles edge cases gracefully without crashing or drawing incorrectly.

## Tests

The following scenarios are covered by the automated unit tests in `TiledWallComponentTest`:
* **`shouldDrawNothingForZeroHeightWall()`**: Verifies that no drawing occurs if the entity has a height of zero.
* **`shouldDrawNothingIfShorterThanTopTile()`**: Verifies that if the entity's total height is less than the calculated height of the `topTile`, the component draws nothing.
* **`shouldNotDrawTopTileWhenHeightIsExact()`**: Verifies that if the entity's height is *exactly* equal to the calculated height of the `topTile`, the component draws nothing.
* **`shouldDrawCorrectNumberOfMiddleTiles()`**: Tests the scenario where the wall height is an integer multiple of the tile heights. It verifies that the correct number of middle tiles are drawn (`N`) along with one top tile.
* **`shouldDrawStretchedTilesForNonIntegerHeight()`**: Verifies the stretching logic for walls with non-integer heights.