# Hover Logic

## Overview
The **Hover Logic** system provides interactive feedback when the player hovers over UI elements or in‑game objects. It improves user experience by giving contextual information, highlighting interactive areas, and preventing user confusion. This feature is designed to be lightweight, modular, and easily extendable to new UI components.

---

## Motivation
- Enhance **player feedback** by showing tooltips, highlights, or animations when hovering.  
- Reduce **user frustration** by making it clear which elements are interactive.  
- Provide a **consistent interaction model** across different UI components (inventory, HUD, menus).  

---

## Design Goals
- **Modularity**: Hover logic is encapsulated in its own component so it can be attached to any entity or UI element.  
- **Reusability**: The same hover behavior can be reused across multiple screens or game areas.  
- **Extensibility**: Developers can easily add new hover effects (e.g., glow, tooltip, sound).  
- **Performance**: Lightweight checks to avoid unnecessary overhead during rendering.  

---

## Architecture
The Hover Logic is implemented as a **component** that listens for pointer events and triggers visual or functional responses.

### Key Classes
- **`HoverLogicComponent`**  
  - Core class that detects when the mouse or pointer enters/exits a UI element.  
  - Exposes events: `onHoverEnter`, `onHoverExit`.  

- **`TooltipDisplay` (optional)**  
  - Subscribes to hover events and shows contextual text/tooltips.  

- **`HighlightEffect` (optional)**  
  - Subscribes to hover events and applies a visual highlight (e.g., border, glow).  

---

## Usage
### Attaching Hover Logic
```java
Entity button = new Entity()
    .addComponent(new HoverLogicComponent())
    .addComponent(new TooltipDisplay("Click to start"))
    .addComponent(new HighlightEffect());
```

- When the player hovers over the button:
  - `HoverLogicComponent` detects the event.  
  - `TooltipDisplay` shows the tooltip.  
  - `HighlightEffect` applies a glow.  

---

## Event Flow
1. **Pointer enters** element → `onHoverEnter` triggered.  
2. Subscribed components (tooltip, highlight, sound) respond.  
3. **Pointer exits** element → `onHoverExit` triggered.  
4. Subscribed components hide tooltip, remove highlight, etc.  

---

## Example Scenarios
- **Inventory Items**: Show item name and stats when hovered.  
- **HUD Buttons**: Highlight buttons when hovered to indicate interactivity.  
- **Map/Minimap**: Display location names or objectives when hovered.  

---

## Future Improvements
- Add **sound effects** on hover. (already on Main Menu)
- Support **controller/keyboard focus** as a hover equivalent.  
- Allow **custom animations** (e.g., scaling, pulsing).  

---

## Related Components
- `PlayerStatsDisplay`  
- `MinimapDisplay`  
- `GameAreaDisplay`  
- `MainGameScreen` (wires hover logic into UI creation)  
<img width="1312" height="833" alt="image" src="https://github.com/user-attachments/assets/443f0b2e-13ca-4f19-bfb6-b7b34a5082d5" />
