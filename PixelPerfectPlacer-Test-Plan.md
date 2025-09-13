# **`PixelPerfectPlacer` Test Plan**

## Goal

Ensure that the component correctly positions and scales child actors relative to a background image.

* The component must correctly transform top-left pixel coordinates into Scene2D's bottom-left coordinate system.
* The component must accurately scale the position and size of overlay actors in sync with the background image's scaling.
* The component must handle both uniform and non uniform (stretched) scaling of the background image.
* The component must be handle edge cases, such as null inputs.

## Setup

The logic will be verified using **unit testing** with a mocked `Texture` and mocked child `Actor`s.

**Dependencies:**
* `Actor`: Child actors will be mocked or spied on using `Mockito` to verify that `setBounds()` is called with the correct calculated values.
* `Texture`: Will be mocked using `Mockito` to provide a fixed, known texture size for predictable calculations.
* `PixelPerfectPlacer`: A real instance will be created and manipulated to trigger its layout logic.

This test environment is created before each test:
1. A mock `Texture` is initialized with a standard size.
2. The `PixelPerfectPlacer` instance is created using this texture.
3. Mock `Actor`s are created to be added to the placer.

## Test Cases

**constructor and `addOverlay()`**

* **`shouldInitializeCorrectlyWithValidTexture`**
  * **Purpose:** To verify that the constructor correctly sets up the internal `Image` and `Group`, adding to `Stack`.
  * **Method:** Instantiate `PixelPerfectPlacer` with a valid mock texture.

* **`shouldAddActorAndTransformCoordinatesCorrectly`**
  * **Purpose:** To confirm that the `addOverlay` method correctly transforms the input top-left `Rect` into a bottom-left coordinate system.
  * **Method:** Add a single overlay with a known `Rect` (with `x=100, y=50, w=200, h=100`) to a placer with a known texture size (800x600).
  * **Expected Outcome:** The internal `OverlayConstraint` record should store a transformed `Rect` where `y = 600 - (50 + 100) = 450` and the overlay is added to the group.

* **`shouldHandleNullActorOrRectGracefully`**
  * **Purpose:** To ensure the component is handles invalid inputs.
  * **Method:** Call `addOverlay` with a null `Actor` and then with a null `Rect`.
  * **Expected Outcome:** A `NullPointerException` or `IllegalArgumentException` should be thrown respectively.

**`layout()` method**

* **`shouldSetBoundsCorrectlyWithUniformScaling`**
  * **Purpose:** To verify that overlay bounds are scaled correctly when the background image is resized uniformly.
  * **Method:** Add an overlay with a known `Rect`, then simulate the layout process by setting the `PixelPerfectPlacer`s size to double the texture size.
  * **Expected Outcome:** `actor.setBounds()` should be called with each coordinate and dimension multiplied by the scale factor.

* **`shouldSetBoundsCorrectlyWithNonUniformScaling`**
  * **Purpose:** To ensure the layout method works correctly when the background image is stretched.
  * **Method:** Add an overlay with a known `Rect` and set the `PixelPerfectPlacer`s size to a non uniform scale.
  * **Expected Outcome:** `actor.setBounds()` should be called with `x` and `width` scaled by `scaleX`, and `y` and `height` scaled by `scaleY`.

* **`shouldHandleZeroScaleWithoutCrashing`**
  * **Purpose:** To verify that the layout method handels zero scale.
  * **Method:** Add an overlay, then set the `PixelPerfectPlacer`'s size to `(0, 0)`.
  * **Expected Outcome:** The method should complete without throwing a `DivisionByZero`.

* **`shouldUpdateLayoutForMultipleOverlays`**
  * **Purpose:** To confirm that all added overlays are correctly updated during a single layout pass.
  * **Method:** Add two or more overlays with different `Rect`s and set a scale.
  * **Expected Outcome:** `actor.setBounds()` is called once for each actor with their corresponding scaled bounds.

## Manual Testing

Visual verification is essential to catch subtle alignment or scaling issues that unit tests might miss. This is done by verifying that the overlays are placed correctly.
