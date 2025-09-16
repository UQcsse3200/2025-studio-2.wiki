# Pause Menu
The pause menu is a UIComponent that allows players to pause the game and presents options as tabs like inventory, upgrades, settings and map, as well as restart, exit to main menu, and exit to desktop options.

## Features

### Tabs
- **Inventory Tab**: Displays the player's current inventory and allows interaction with items.
- **Upgrades Tab**: Shows available player upgrades and progression.
- **Settings Tab**: Allows players to adjust game settings.
- **Map Tab**: Displays the game map.

### Bottom Buttons
- **Exit to Desktop**: Closes the game.
- **Exit to Main Menu**: Returns the player to the main menu screen.
- **Restart**: Restarts the current game session.

---

## Implementation

The PauseMenuDisplay class handles:
- Overlay creation using a semi-transparent black background.
- Layout with **Scene2D Table and Stack** components.
- Dynamic tab switching with `setTab(Tab tab)` and `updateTabContent()`.
- Bottom button actions using `ClickListener`s.
- Integration with `MainGameScreen`, `Entity`, and `GdxGame` objects.
- Lifecycle management (`create()`, `setVisible()`, `dispose()`).

Key components:
- `rootTable`: Main container for the pause menu.
- `tabBar`: Holds buttons for tab navigation.
- `tabContent`: Displays the content of the currently active tab.
- `bottomButtons`: Contains actionable buttons for quitting or restarting the game.
- `blackTexture`: Semi-transparent background overlay.

### Tab Switching
pauseMenu.setTab(PauseMenuDisplay.Tab.SETTINGS);

### Visibility
pauseMenu.setVisible(true);

### Bottom Buttons
addBottomButton(String name, Runnable action);

### Usage
Players can access the pause menu during gameplay to:
View inventory items and use them.
Check and purchase upgrades.
Adjust settings like audio and keybinds.
Navigate the map.
Exit or restart the game through bottom buttons.

### See also

* [UI](UI): Rendering UI elements on the game screen.
* [Tooltip System](Tooltip-System)
* [Settings Tab](Settings-Tab)
* [Inventory UI](Inventory-UI)