# Pixel Perfect Placer

## Overview

The `PixelPerfectPlacer` is a custom UI layout component (inherits Stack) designed to solve the challenge of positioning and scaling child actors (like buttons or tables) onto a background image with pixel-perfect accuracy.

Allows users to define the position and size of elements using the pixel coordinates (using GIMP). The component then automatically handles the translation and scaling required to make it work on any screen resolution.

Perfect fort creating custom inventory screens

## File

*   `core/src/main/java/com/csse3200/game/ui/PixelPerfectPlacer.java`

## The `PixelPerfectPlacer` Component

The component acts as a container that extends `Stack`. It layers an `overlayGroup` on top of a `backgroundImage` and manages the layout of any added actors. Its primary responsibility is to translate pixel based layout rules into Scene2D's world-coordinate system.

### Key Fields
*   `backgroundImage`: The `Image` actor that serves as the background.
*   `overlayGroup`: A `Group` that holds all the child actors to be placed on top of the background.
*   `overlays`: An `Array` that stores each child actor along with its coordinates and size.
*   `textureWidth`, `textureHeight`: The original, native pixel dimensions of the background texture. Used for calculating the scaling factor.

### `addOverlay(Actor actor, Rect rect)`
This is the main method for adding content to the placer.
*   **actor**: The UI element you want to place (could be anything, like a `Table`, `Button`, `Image`, or even another `PixelPerfectPlacer`).
*   **rect**: A simple record defining the position and size of the actor in **top-left pixel coordinates**. These values are taken from the selection tool after defining a rectangular region.

This method internally transforms the top-left coordinates into Scene2D's required bottom-left coordinates before storing them.

### `layout()`
This is the core of the component's logic and is called automatically by the Scene2D framework whenever a redraw is needed.
1.  It gets the current on-screen size of the `backgroundImage`.
2.  Then calculates `scaleX` and `scaleY` factors by comparing the on-screen size to the original `textureWidth` and `textureHeight`.
3.  It iterates through every overlay actor it manages, it then scales each of the stored actots appropriately.
4.  It finally calls `actor.setBounds()` with the newly calculated scaled values.

### Example Usage
Here is an example of using `PixelPerfectPlacer` to build an inventory screen where a 4x4 grid is precisely positioned over a background image.

```java
public class InventoryTab {
  private final Texture bgTex = new Texture("inventory-screen/inventory-selected.png"); // Bg texture for our placer
  private static final Rect GRID_PX = new Rect(371, 247, 586, 661); // Position of the grid over the image
  // ... (other fields)

  @Override
  public Actor build(Skin skin) {
    PixelPerfectPlacer placer = new PixelPerfectPlacer(bgTex); // out Pixel Perfect Placer

    Table grid = new Table(); // create a grid table
    placer.addOverlay(grid, GRID_PX); // add the grid table at this position

    // ... (rest of the code)
  }
}
```

## Testing Summary

## Approach
Unit tests use a mocked `Texture` to provide a fixed size and mocked child `Actor`s to verify that `setBounds()` is called with correctly calculated coordinates and dimensions.

## Test Plan
[[PixelPerfectPlacer Test Plan | PixelPerfectPlacer Test Plan]]