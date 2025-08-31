# Tooltip System

The tooltip system provides an easy way to display contextual information to the user when they interact with game objects.

## Overview

The tooltip system consists of:
- **TooltipComponent** - Attach to entities to make them display tooltips on collision
- **TooltipDisplay** - UI component that renders tooltips on screen
- **TooltipStyle** - Predefined visual styles for different tooltip types
- **TooltipManager** - Static utility methods for tooltip management

## Quick Start

### 1. Add the Tooltip Display to the UI

In the game area's UI creation method, add the tooltip display:

```java
private void displayUI() {
    Entity ui = new Entity();
    ui.addComponent(new GameAreaDisplay("Box Forest"));
    ui.addComponent(new TooltipSystem.TooltipDisplay());
    spawnEntity(ui);
}
```

### 2. Add Tooltips to Entities

Attach a tooltip component to any entity you want to show tooltips for:

```java
// Basic tooltip with default styling
entity.addComponent(new TooltipSystem.TooltipComponent("Press E to interact"));

// Tooltip with custom styling
entity.addComponent(new TooltipSystem.TooltipComponent(
    "Warning: Low health!", 
    TooltipSystem.TooltipStyle.WARNING
));
```

### 3. Set Up Collision Detection

Make sure the game area uses `ObjectContactListener` for proper collision detection:

```java
public class YourGameArea extends GameArea {
    @Override
    public void create() {
        super.create();
        
        // Use ObjectContactListener for tooltip collision detection
        ServiceLocator.getPhysicsService().getPhysics().setContactListener(
            new ObjectContactListener()
        );
    }
}
```

## Tooltip Styles

The system provides three predefined styles:

| Style | Description | Use Case |
|-------|-------------|----------|
| `DEFAULT` | White text on dark background | General information, instructions |
| `SUCCESS` | Green text styling | Positive feedback, achievements |
| `WARNING` | Red/orange text styling | Warnings, dangers, alerts |

### Example Usage

```java
// Information tooltip
entity.addComponent(new TooltipSystem.TooltipComponent(
    "This is a treasure chest", 
    TooltipSystem.TooltipStyle.DEFAULT
));

// Success tooltip
entity.addComponent(new TooltipSystem.TooltipComponent(
    "Level completed!", 
    TooltipSystem.TooltipStyle.SUCCESS
));

// Warning tooltip
entity.addComponent(new TooltipSystem.TooltipComponent(
    "Danger: Explosive barrel", 
    TooltipSystem.TooltipStyle.WARNING
));
```

## Detection Radius

You can control how close players need to be to trigger tooltips using width and height multipliers. These multipliers scale the trigger area relative to the entity's size.

### Basic Detection Radius

```java
// Default detection (same size as entity)
entity.addComponent(new TooltipSystem.TooltipComponent(
    "Default detection area", 
    TooltipSystem.TooltipStyle.DEFAULT,
    1.0f,  // Same width as entity
    1.0f   // Same height as entity
));

// Close contact required (smaller detection area)
entity.addComponent(new TooltipSystem.TooltipComponent(
    "You need to get very close", 
    TooltipSystem.TooltipStyle.DEFAULT,
    0.8f,  // 80% of entity width
    0.8f   // 80% of entity height
));

// Medium range detection
entity.addComponent(new TooltipSystem.TooltipComponent(
    "Medium range detection", 
    TooltipSystem.TooltipStyle.DEFAULT,
    2.0f,  // 2x entity width
    2.0f   // 2x entity height
));

// Large detection radius (appears from far away)
entity.addComponent(new TooltipSystem.TooltipComponent(
    "This appears from far away!", 
    TooltipSystem.TooltipStyle.WARNING,
    5.0f,  // 5x wider detection area
    5.0f   // 5x taller detection area
));
```

### Asymmetric Detection Areas

You can create different detection shapes by using different width and height multipliers:

```java
// Wide horizontal detection (good for signs or barriers)
entity.addComponent(new TooltipSystem.TooltipComponent(
    "Wide horizontal detection", 
    TooltipSystem.TooltipStyle.DEFAULT,
    4.0f,  // Very wide horizontally
    1.5f   // Only slightly taller vertically
));

// Tall vertical detection (good for doors or tall objects)
entity.addComponent(new TooltipSystem.TooltipComponent(
    "Tall vertical detection", 
    TooltipSystem.TooltipStyle.DEFAULT,
    1.5f,  // Slightly wider
    3.0f   // Much taller
));
```

### Detection Radius Guidelines

| Multiplier Range | Effect | Best Use Cases |
|------------------|--------|----------------|
| `0.5 - 0.9` | Requires very close contact | Interactive objects, pickups |
| `1.0` | Default (entity size) | Standard tooltips |
| `1.5 - 2.5` | Medium range detection | Important information, hints |
| `3.0 - 5.0` | Large detection area | Warnings, area descriptions |
| `5.0+` | Very large area | Major landmarks, zone transitions |

## Implementation Details

### File Structure

All tooltip functionality is consolidated in:
- `TooltipSystem.java` - Main tooltip system with all components

### Dependencies

The tooltip system requires:
- **Box2D Physics** - For collision detection
- **Scene2D UI** - For tooltip rendering
- **commodore64 skin** - For UI styling
- **ObjectContactListener** - For proper collision event handling

### Collision Events

The tooltip system listens for these collision events:
- `"collisionStart"` - Shows tooltip when player enters collision area
- `"collisionEnd"` - Hides tooltip when player exits collision area

## Example Implementation

A complete example from `ForestGameArea.java`:

```java
public class ForestGameArea extends GameArea {
    @Override
    public void create() {
        super.create();
        
        // Set up collision detection for tooltips
        ServiceLocator.getPhysicsService().getPhysics().setContactListener(
            new ObjectContactListener()
        );
        
        // Create entities with tooltips
        createObjects();
    }
    
    private void createObjects() {
        // Create a box with default tooltip
        Entity box = BoxFactory.createBox();
        box.addComponent(new TooltipSystem.TooltipComponent("This is a wooden box"));
        spawnEntity(box);
        
        // Create a key with success tooltip
        Entity key = CollectableFactory.createKey();
        key.addComponent(new TooltipSystem.TooltipComponent(
            "Collect this key!", 
            TooltipSystem.TooltipStyle.SUCCESS
        ));
        spawnEntity(key);
    }
    
    @Override
    protected void spawnUI() {
        Entity ui = new Entity();
        ui.addComponent(new UIComponent(stage));
        
        // Add tooltip display to UI
        stage.addActor(TooltipSystem.TooltipDisplay.getInstance());
        
        spawnEntity(ui);
    }
}
```

## See Also

- [UI](UI.md) - UI system overview.