# Map System

## Overview

The minimap system provides a way to display a top-down view of the game world and track the positions of entities, such as the player and NPCs. The system is designed around a Heads-Up Display (HUD) component that is visible during gameplay.

The architecture is built around the `MinimapService` that stores all map-related data. The `MinimapDisplay` UI component then renders this data to the screen.

## Key Components

| Class | Role | Description |
| :--- | :--- | :--- |
| **`MinimapComponent`**| **Entity Tag** | A component that you add to any entity you want to appear on the map. It registers the entity with the `MinimapService` when created. |
| **`MinimapService`** | **Data Authority** | A global service that holds the state of the minimap. It knows which map texture to use, the world dimensions, and which entities are being tracked. It does **not** manage UI elements directly. |
| **`MinimapDisplay`**| **HUD Renderer** | A `UIComponent` that renders the small, fixed-size minimap visible during gameplay. The tracked entities are added to this component by the global Minimap service for rendering. |

## How It Works

The system is designed to decouple the data (what to track) from the rendering (how to draw).

1. **Initialization**: When a game area loads, it must create and registers the `MinimapService`. It provides the service with the level-specific map texture, the total size of the world that texture represents, and the world coordinate of the texture's bottom-left corner (origin).

2. **Display Creation**: A `MinimapDisplay` component is created and added to the main game UI. It reads the map configuration from the service and sets up its small, fixed-size view in a corner of the screen..

3. **Entity Tracking**:
    * Any entity (like the player) that has a `MinimapComponent` is automatically registered with the `MinimapService` when it's created. The component provides an `Image` that acts as a template for the marker.
    * The minimap service automatically adds this entity to the display to be tracked and rendered.

4. **Rendering Loop**:
    * Both `MinimapDisplay`'s `update()` method runs a loop every frame.
    * It calculates a scale factor based on the camera's zoom and its own on-screen size.
    * It then moves the main map texture in the minimap viewport to simulate the camera moving over the world.
    * Finally, it gets the latest list of tracked entities from the `MinimapService` and calculates the correct position for each marker and updates them accordingly.

## Usage Guide

In your `GameArea` (e.g., `LevelOneGameArea.java`), you need to create and register the `MinimapService` after you've created your terrain.
The `GameArea` class itself has a `createMinimap` method which takes in a `minimapTexture` as an argument that you can call to create the minimap for that game area.


### Tracking an Entity

To make an entity appear on the map, simply add a `MinimapComponent` to it.

```java
// In PlayerFactory.java
public static Entity createPlayer() {
    Entity player = new Entity()
        // ... other components
        .addComponent(new MinimapComponent("images/player_marker.png"));
    
    return player;
}
```

### Changing Marker Appearance

You can change a marker's icon or color at any time by getting the `MinimapComponent` from an entity.

```java
// Example of changing the player's marker to red
Entity player = getPlayer(); // Assume this gets the player entity
MinimapComponent minimapComp = player.getComponent(MinimapComponent.class);

if (minimapComp != null) {
    // Tint the existing marker red
    minimapComp.tintMarker(Color.RED);

    // Or change the icon entirely
    // minimapComp.setMarker("images/new_player_marker.png");
}
```
## Class UML Diagram

<img width="1239" height="865" alt="image" src="https://github.com/user-attachments/assets/2ff59b07-8e32-4383-a95f-d26866efa28e" />

