# Pause Menu

The **Pause Menu** is a `UIComponent` overlay that pauses gameplay and surfaces key game UIs as **tabs** (Inventory, Upgrades, Settings, Objectives, Codex). It also provides quick actions like **Save Level**, **Restart**, **Exit to Main Menu**, and **Exit to Desktop**.

When shown, the Pause Menu:
- Darkens the game using a semi-transparent black overlay.
- Disables player movement input.
- Hides HUD elements (minimap, health, stamina, title, exit icons) while visible.
- Enables keyboard/controller navigation for the currently active tab (where applicable).

---

## Features

### Tabs
- **Inventory** — per-slot, per-instance grid with selection highlighting; supports navigation.
- **Upgrades** — view/purchase player upgrades and progression.
- **Objectives** — track current objectives at a glance.
- **Settings** — adjust audio and other preferences.
- **Codex** — browse unlocked lore entries.

> Tabs are switchable at runtime; the Pause Menu dynamically rebuilds the tab’s content area when you switch.

### Bottom Buttons (context-aware)
- **Settings** — jumps directly to the Settings tab (hidden while already on Settings).
- **Codex** — jumps directly to the Codex tab (hidden while already on Codex).
- **Save Level** — saves the current level/state (`GdxGame.saveLevel(...)`).
- **Restart** — restarts the current session (`GdxGame.ScreenType.MAIN_GAME`).
- **Exit to Main Menu** — returns to main menu (ends session in `StatsTracker`).
- **Exit to Desktop** — quits the game (ends session in `StatsTracker`).

---

## Implementation

**Class:** `PauseMenuDisplay`

### Responsibilities
- Build the overlay with **Scene2D** `Stack` + `Table`.
- Maintain a **tab bar** and a **tab content** area.
- Route input to the correct navigation component.
- Toggle game/UI state (HUD visibility, input enabling/disabling).
- Provide bottom buttons and wire their actions.

### Key Components & Fields
- `rootTable` — full-screen container holding the overlay stack.
- `blackTexture` — a 1×1 RGBA pixmap tinted to (0,0,0,0.7) for the dim background.
- `tabContent` — where the active tab’s UI is placed.
- `bottomButtons` — row of action buttons (Settings, Codex, Save, etc.).
- `currentTab` — one of `INVENTORY, UPGRADES, SETTINGS, OBJECTIVES, CODEX`.
- `inventoryTab`, `upgradesTab`, `objectivesTab`, `settingsTab`, `codexTab` — tab implementations exposing `Actor build(Skin skin)`.
- `navigationComponent` — `InventoryNavigationComponent` for Inventory grid movement/selection.
- `pauseMenuNavigationComponent` — handles high-level navigation across non-Settings tabs.

### Lifecycle
- `create()`  
  - Builds overlay, registers navigation components, wires event listeners (e.g., `refreshInventoryGrid`), and attaches to the stage.  
  - Starts hidden (`setVisible(false)`).
- `setVisible(boolean visible)`  
  - Shows/hides the overlay, hides/shows HUD, and enables/disables input components appropriately.
- `setTab(Tab tab)`  
  - Switches active tab and refreshes `tabContent`. Inventory navigation is enabled **only** on the Inventory tab.
- `updateTabContent()`  
  - Rebuilds the active tab’s UI and re-populates bottom buttons based on context.
- `dispose()`  
  - Disposes the black overlay texture and removes the root actor.

### Input & Navigation
- When **visible**:
  - Player movement (`KeyboardPlayerInputComponent`) is disabled.
  - **Inventory** tab: `InventoryNavigationComponent` is enabled.
  - **Other** tabs: `InventoryNavigationComponent` is disabled.
  - `PauseMenuNavigationComponent` is enabled for all tabs **except** Settings (to avoid conflicting with input fields/sliders).
- When **hidden**:
  - Navigation components are disabled, and any held Q/E keys are released to avoid sticky input.

### HUD Coordination
On show/hide the menu also toggles visibility for:
- `minimap` (via `MinimapDisplay`), `health`, `stamina`, `exit`, `title`  
so the pause overlay is visually clean.

---

## API Snippets

### Show/Hide
```java
pauseMenu.setVisible(true);   // show
pauseMenu.setVisible(false);  // hide
```

### Switch Tab
```java
pauseMenu.setTab(PauseMenuDisplay.Tab.SETTINGS);
```

### Refresh Inventory Highlighting
```java
entity.getEvents().trigger("refreshInventoryGrid");
```

### Build a Clickable Scaffold (utility)
`makeTabScaffold(...)` returns a `PixelPerfectPlacer` you can use to place:
- a **named** `"closeButton"` that unpauses and hides the pause UI
- clickable tab hotspots (by enum)

```java
PixelPerfectPlacer placer = PauseMenuDisplay.makeTabScaffold(
    screen,
    bgTexture,
    new PixelPerfectPlacer.Rect( /* close rect */ ),
    Map.of(
        PauseMenuDisplay.Tab.INVENTORY,  new PixelPerfectPlacer.Rect(...),
        PauseMenuDisplay.Tab.UPGRADES,   new PixelPerfectPlacer.Rect(...)
        // etc.
    )
);
```

---

## Extending the Pause Menu

To add a new tab:
1. Create a tab class with `Actor build(Skin skin)`.
2. Add an enum entry to `PauseMenuDisplay.Tab`.
3. Return your tab’s `build(skin)` in the `switch` inside `updateTabContent()`.
4. (Optional) Add a bottom button to jump directly to the tab.

The Pause Menu will handle visibility, input routing, and HUD coordination.

---

## Computer Terminal (brief semantic note)

The **Computer Terminal** uses its own full-screen overlay UI (separate component) to present a CAPTCHA-style puzzle. When open, it:
- Pauses the game (like the Pause Menu) and captures input.
- Uses **E** to close the overlay.
- Emits a single result event upon submit (success/failure plus the selected set).

> The Terminal has its own dedicated page (coming soon). For now, know that it **coexists** with the Pause Menu but runs as an independent overlay with its own input capture and visibility rules.

---

## Usage Summary

Players can open the Pause Menu during gameplay to:
- Inspect and use **Inventory**.
- Review and purchase **Upgrades**.
- Check **Objectives**.
- Adjust **Settings** (audio, etc.).
- Read the **Codex**.
- **Save**, **Restart**, or **Exit** via bottom buttons.

---

## See also

- [UI](UI) – Rendering UI elements on the game screen  
- [Tooltip System](Tooltip-System)  
- [Settings Tab](Settings-Tab)  
- [Inventory UI](Inventory-UI)  
- [Computer Terminal](https://github.com/UQcsse3200/2025-studio-2/wiki/Computer-Terminal-(CAPTCHA)-—--Mini-Wiki)