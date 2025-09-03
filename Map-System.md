# Map System

## Overview

The minimap system provides a way to display a top-down view of the game world and track the positions of entities, such as the player and NPCs. The system is designed to be flexible, supporting both a small, fixed-size Heads-Up Display (HUD) minimap and a larger map within the pause menu.

The architecture is built around the `MinimapService` that stores all map-related data. UI components, like `MinimapDisplay` and `MapDisplay`, can then render this data in different ways.

## Key Components

| Class | Role | Description |
| :--- | :--- | :--- |
| **`MinimapComponent`**| **Entity Tag** | A component that you add to any entity you want to appear on the map. It registers the entity with the `MinimapService` when created. |
| **`MinimapService`** | **Data Authority** | A global service that holds the state of the minimap. It knows which map texture to use, the world dimensions, and which entities are being tracked. It does **not** manage UI elements directly. |
| **`MinimapDisplay`**| **HUD Renderer** | A `UIComponent` that renders the small, fixed-size minimap visible during gameplay. It reads data from the service and builds its own visual representation. |
| **`MapDisplay`** | **Menu Renderer** | A `Table` actor that renders the large, expandable map inside a menu (e.g., the pause screen). It also reads data from the service and updates itself every frame. |

## How It Works

The system is designed to decouple the data (what to track) from the rendering (how to draw).

1. **Initialization**: When a game area loads, it must create and registers the `MinimapService`. It provides the service with the level-specific map texture, the total size of the world that texture represents, and the world coordinate of the texture's bottom-left corner (origin).

2. **Display Creation**:
    * A `MinimapDisplay` component is created and added to the main game UI. It reads the map configuration from the service and sets up its small, fixed-size view.
    * A `MapDisplay` actor is also created for the pause menu's map tab. It also reads the map configuration from the service and prepares to render a large, expandable view.

3. **Entity Tracking**:
    * Any entity (like the player) that has a `MinimapComponent` is automatically registered with the `MinimapService` when it's created. The component provides an `Image` that acts as a template for the marker.
    * The service maintains a central list of all these tracked entities.

4. **Rendering Loop**:
    * Both `MinimapDisplay` (in its `update()` method) and `MapDisplay` (in its `act()` method) run a loop every frame.
    * In this loop, they get the latest list of tracked entities from the `MinimapService`.
    * Each display is responsible for managing its **own set of markers**. It ensures it has one marker for every tracked entity, creating new ones or removing old ones as needed.
    * Finally, it calculates the position of each marker by converting the entity's world coordinates into the local coordinates of its own display area. This ensures markers scale and position correctly whether the map is small or large.

## Usage Guide

### 1. Setting up the Service

In your `GameArea` (e.g., `ForestGameArea.java`), you need to create and register the `MinimapService` after you've created your terrain.

```java
// In your GameArea's create() method
private void setupMinimap() {
    // Get the required assets and dimensions
    Texture minimapTexture = ServiceLocator.getResourceService().getAsset("images/minimap.png", Texture.class);
    Vector2 worldSize = new Vector2(
        terrain.getMapBounds(0).x * terrain.getTileSize(),
        terrain.getMapBounds(0).y * terrain.getTileSize()
    );

    // Assuming the map texture's bottom-left corner corresponds to world origin (0,0)
    Vector2 origin = new Vector2(0, 0);

    // Create and register the service
    MinimapService minimapService = new MinimapService(minimapTexture, worldSize, origin);
    ServiceLocator.registerMinimapService(minimapService);
}
```

### 2. Adding the Displays

**For the HUD Minimap:**
In the `GameArea`, create a UI entity for the `MinimapDisplay`.

```java
// In your GameArea's create() method
private void spawnMinimapUI() {
    Entity minimapEntity = new Entity();
    
    MinimapDisplay.MinimapOptions options = new MinimapDisplay.MinimapOptions();
    options.position = MinimapDisplay.MinimapPosition.TOP_RIGHT; // Or any other corner

    minimapEntity.addComponent(new MinimapDisplay(150f, options));
    spawnEntity(minimapEntity);
}
```

**For the Pause Menu Map:**
The `MapTab` class already handles the creation of the `MapDisplay`. Just ensure it's called from the `PauseMenuDisplay`.

### 3. Tracking an Entity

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

### 4. Changing Marker Appearance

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
<img width="1206" height="703" alt="image" src="https://github.com/user-attachments/assets/15e65be5-4ece-4915-97cc-ef638b03c5b3" />
