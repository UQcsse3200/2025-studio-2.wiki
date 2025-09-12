# **`TiledPlatformComponent` Test Plan**

## Goal

Ensure that the `TiledPlatformComponent` renders platforms correctly under a variety of conditions. 
The component's logic is responsible for dynamically scaling the platform texture tiles based on the entity's world size.
* The component must draw the correct sequence of tiles (left, middle, right) for any given platform width and height combination.
* The component must handle platforms narrower than two tiles by correctly rendering the special "merged" view.
* The component must stretch tiles appropriately to ensure there are no visual gaps or overlaps, regardless of the platform's width.
* The component must correctly handle tiles with non-square aspect ratios by appropriately stretching the textures slightly.
* The component must be not fail in case ofinvalid inputs like zero width platforms etc.

## Setup

The component's logic is self-contained and visual. Therefore, the primary testing method will be **unit testing** with a **mocked `SpriteBatch`**. This allows us to verify the arguments passed to the `draw()` method without needing to render to the screen.

**Dependencies:**
* `SpriteBatch`: Will be mocked using `Mockito` to capture and verify draw calls.
* `TextureRegion`: Real `TextureRegion` objects will be used, but they will point to a mocked `Texture`. `Mockito.spy()` will be used on the regions to track their usage.
* `Entity`: A real `Entity` instance will be used to provide position and scale data to the component.

A standardized test environment is created before each test run:
1. A mock `SpriteBatch` and mock `Texture` are initialized.
2. Three `TextureRegion` objects (`leftEdge`, `middleTile`, `rightEdge`) are created from the mock `Texture`.
3. The tile dimensions are fixed to a known size (16x16 pixels) to make test calculations predictable and simple.
4. A new `Entity` is created and placed at `(0, 0)` for consistent positioning.

## Test Cases

**Constructor Logic**

* **`shouldThrowAssertionErrorForMismatchedTileDimensions`**
  * **Purpose:** To verify the constructor's assertion that all tile regions have identical dimensions.
  * **Method:** Instantiate `TiledPlatformComponent` with a `middleTile` that has a different height than the `leftEdge` and `rightEdge`.
  * **Expected Outcome:** An `AssertionError` is thrown, confirming the validation works.

**Drawing Logic (`draw()` method)**

* **`shouldNotDrawAnythingForZeroWidthPlatform`**
  * **Purpose:** To test the guard clause that prevents drawing when the platform has no width.
  * **Method:** Set the entity's scale to `(0f, 1f)`. Call `draw()`.
  * **Expected Outcome:** The `spriteBatch` receives no calls (`verifyNoInteractions`).

* **`shouldDrawHalvesForPlatformLessThanTwoTilesWide`**
  * **Purpose:** To verify the special rendering case for very narrow platforms.
  * **Method:** Set the entity's scale to a width that is less than two tile widths (`1.5f`). Call `draw()`.
  * **Expected Outcome:**
    1. Exactly two draw calls are made.
    2. The first call uses the pre-calculated `leftEdgeHalf` texture region.
    3. The second call uses the pre-calculated `rightEdgeHalf` texture region.
    4. Each draw call covers exactly half of the entity's total width (`0.75f` each).

* **`shouldDrawOnlyEdgesForTwoTileWidePlatform`**
  * **Purpose:** To test the boundary case where a platform is exactly two tiles wide, meaning no middle tiles should be drawn.
  * **Method:** Set the entity's scale to `(2f, 1f)`. Call `draw()`.
  * **Expected Outcome:**
    1. Exactly two draw calls are made, in a specific order.
    2. The first call draws the `leftEdge`.
    3. The second call draws the `rightEdge`.
    4. Each tile is drawn with a width of `1f`.

* **`shouldDrawStretchedTilesForNonIntegerWidthPlatform`**
  * **Purpose:** To verify the core stretching logic for platforms whose width is not a perfect multiple of the tile width.
  * **Method:** Set the entity's scale to a non-integer width like `(3.5f, 1f)`. Call `draw()`.
  * **Expected Outcome:**
    1. The number of tiles drawn is `ceil(3.5 / 1.0) = 4`.
    2. The stretched width of each tile is `3.5f / 4 = 0.875f`.
    3. Four draw calls are made in the correct order: `leftEdge`, `middleTile`, `middleTile`, `rightEdge`.
    4. Each of the four draw calls uses the calculated stretched width of `0.875f`.

* **`shouldDrawCorrectNumberOfMiddleTiles`**
  * **Purpose:** To verify that for larger platforms, the correct number of middle tiles are rendered.
  * **Method:** Set the entity's scale to a large integer width `(10f, 1f)`. Call `draw()`.
  * **Expected Outcome:**
    1.  One draw call for `leftEdge`.
    2.  Eight draw calls for `middleTile` (`10 - 2 = 8`).
    3.  One draw call for `rightEdge`.

* **`shouldHandleDifferentAspectRatio`**
  * **Purpose:** To ensure the component's calculations can handle aspect ratio other than 1:1.
  * **Method:** Create tile regions with a different aspect ratio (32x16 in this case). Set an entity scale and calculate the expected number of tiles and stretched width based on the new aspect ratio.
  * **Expected Outcome:** The number of draw calls and their dimensions match the calculations based on the new aspect ratio.

## Manual Testing
Manual testing is done to ensure that the platfroms have correct appearance.
This is done by inspecting that the previously implemented game areas have platfroms that are textured correctly.

**Checklist:**
* **No Seams:** Verify there are no gaps or overlaps between tiles.
* **Narrow Platforms:** Confirm that platforms narrower than two tiles render correctly with little to no distortion.
