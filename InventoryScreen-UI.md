# InventoryScreen UI

## Overview
The **Inventory UI** is rendered inside the **Pause Menu** and currently provides five tabs:

- **Inventory** — 4×4 item grid layered over the inventory background.
- **Upgrades** — shows player upgrade visuals (e.g., jetpack, glider, dash) and related hotspots.
- **Objectives** — lists collected/active objectives as banner rows.
- **Settings** — quick in-game settings (volume, brightness, key rebinding).
- **Codex** — unlocked lore entries (scrollable reader with progress counter).

> **Conceptual split:**  
> **Inventory, Upgrades, Objectives** are **gameplay-linked** tabs (driven by player state in the current save: inventory items, upgrade bags, objectives).  
> **Settings and Codex** are **meta/system tabs**: they aren’t tied to the player’s inventory contents. **Settings** changes game options; **Codex** surfaces player-wide lore/info the team wants accessible from pause. Treat them as separate from the gameplay inventory model.

---

## Layout & Sizing
All tabs follow a consistent canvas rule:
- **Canvas height** = `2/3` of the screen height.
- **Canvas width** derived from the background art’s **aspect ratio**.
- Canvas is **centered** on screen.
- Clickable regions use **PixelPerfectPlacer** for **pixel-accurate** hotspots that scale with the canvas.

---

## Assets
Place under `core/assets/inventory-screen/` (plus images referenced by each tab):

- `inventory-selected.png` — inventory background.
- `upgrades-selected.png` — upgrades background.
- `objectives-selected.png` — objectives background.
- `empty-item.png` — empty grid slot frame.
- (Per-tab additional art: player/pack/glider/dash textures, objectives banners, etc.)

---

## Tabs

### Gameplay-linked tabs

#### InventoryTab
- **Grid**: 4×4, `10f` cell padding.
- **Placement**: grid overlaid at `Rect(371, 247, 586, 661)` in background pixels.
- **Population rule**: flattens the player’s `InventoryComponent.getInventory()` multiset into per-instance slots (capped at 16).  
  - **Filled**: draw slot border + item icon (if available).  
  - **Empty**: draw `empty-item.png`.  
- **Selection highlight**: when keyboard navigation is enabled, a semi-transparent yellow border overlays the selected cell.
- **Hotspots**: invisible buttons for **Close**, **Upgrades**, **Objectives** (switch tabs without unpausing).
- **APIs for navigation/tooltip**:
  - `getItemAt(int index)` → item id or `null`.
  - `getItemDescriptionAt(int index)` → human-readable description or “Empty Slot…”.

#### UpgradesTab
- Background via `PixelPerfectPlacer`.
- Shows the player sprite centered; conditionally underlays **jetpack** or **glider** (jetpack wins if both present), and **dash** overlay if owned.
- Renders a small stacked “acquired upgrades” list with hover tooltips.
- Hotspots for **Close**, **Inventory**, **Objectives**.

#### ObjectivesTab
- Background via `PixelPerfectPlacer`.
- Reads the `OBJECTIVES` bag and lays out one **banner** per instance (scaled rows with fixed gap).
- Hotspots for **Close**, **Inventory**, **Upgrades**.

### Meta/system tabs

#### SettingsTab (separate from gameplay inventory)
- **Not** backed by `InventoryComponent`. It’s a **system tab**:
  - **Audio**: master/music sliders (live update).
  - **Brightness**: slider updates ambient lighting immediately.
  - **Key Bindings**: click to rebind → capture next key → mark pending (“*”) → **Apply** persists to `UserSettings` and `Keymap`.  
- Provides a temporary **rebinding input listener** attached to the stage; cancels on ESC or when done.

#### CodexTab (separate from gameplay inventory)
- **Not** backed by `InventoryComponent`. It’s a **lore/info tab**:
  - Scrollable list of **unlocked entries** with titles and body text.
  - Displays **unlocked/total** counter.
  - Gives scroll focus to the `ScrollPane` for immediate wheel/arrow use.

> Keeping **Settings** and **Codex** “side-by-side” with gameplay tabs in the Pause Menu improves discoverability, but they don’t participate in inventory/grid logic or player item bags.

---

## Pause Menu Integration
`PauseMenuDisplay` hosts the tabs and coordinates:
- **Overlay** stack: dimmed background + `tabContent` + top tab bar + bottom action row.
- **Visibility**: showing the pause menu hides HUD (minimap, health, stamina, etc.) and disables player movement input.
- **Navigation**:
  - `InventoryNavigationComponent` is **enabled only on Inventory**.
  - `PauseMenuNavigationComponent` is **enabled on non-Settings** tabs (to avoid stealing input from Settings controls).
- **Bottom buttons**: context-aware **Settings**/**Codex** shortcuts (hidden when already on that tab), plus **Save**, **Restart**, **Exit to Main Menu**, **Exit to Desktop**.

---

## Data Sources at a Glance
- **Inventory / Upgrades / Objectives** → player entity’s `InventoryComponent` bags/maps.
- **Settings** → `UserSettings` + `Keymap` (+ live audio/lighting updates).
- **Codex** → `ServiceLocator.getCodexService()` (unlocked entries list and counts).

---

## Usage Snippets

### Show Inventory tab
```java
pauseMenu.setVisible(true);
pauseMenu.setTab(PauseMenuDisplay.Tab.INVENTORY);
```

### Switch to Settings (meta tab; not inventory-driven)
```java
pauseMenu.setTab(PauseMenuDisplay.Tab.SETTINGS);
```

### Build an Inventory tab actor (inside PauseMenuDisplay)
```java
Actor ui = inventoryTab.build(skin);
tabContent.clear();
tabContent.add(ui).expand().fill();
```

### Refresh Inventory highlight when navigation changes
```java
entity.getEvents().trigger("refreshInventoryGrid");
```

---

## Testing Notes
- **Inventory grid population**: assert filled vs. empty slot counts based on `InventoryComponent` multiset (capped to 16).  
  Empties render the `empty-item.png` image; filled slots may render border-only if no icon is available.
- **Navigation highlight**: ensure selected row/col overlays the yellow border on either filled or empty slots.
- **Upgrades/Goals**: verify visibility of jetpack/glider/dash textures based on upgrade bag; objectives banner count matches the multiset.
- **Settings**: simulate rebinding flow (button → “Press Key” → next key captured → pending “*” → Apply saves to `UserSettings`).
- **Codex**: unlocked/total counter reflects `CodexService` and entries scroll properly; stage scroll focus set to the `ScrollPane`.

---

## See also
- [Pause Menu](https://github.com/UQcsse3200/2025-studio-2/wiki/Pause-Menu) — host overlay and tab switching
