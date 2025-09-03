# Inventory UI

## Overview
The Inventory UI is rendered as part of the **Pause Menu**. It supports 4 tabs:

- **Inventory** — shows the inventory background and a 4×4 grid of slots. Empty slots render as a textured frame; filled slots render a blank spacer (until items have icons).
- **Upgrades** — displays an “upgrades-selected” background (no additional widgets yet).
- **Map** — displays a “map-selected” background (no additional widgets yet).
- **Settings** — in‑game quick settings (master/music volume, key binding viewer+rebinder).

All tabs scale to the window with a fixed rule: **the UI canvas uses 2/3 of screen height**, and the **width is derived from the art’s aspect ratio**. The canvas is **centered**

---

## Assets
Place these under `source/core/assets/inventory-screen/`:

- `inventory-selected.png` — background for Inventory tab
- `upgrades-selected.png` — background for Upgrades tab
- `map-selected.png` — background for Map tab
- `empty_item.png` — empty slot frame used in the grid
---

## InventoryTab — Layout & Sizing
**File:** `ui/inventoryscreen/InventoryTab.java`

The Inventory tab uses a `Stack` to layer a background image and an overlay `Table` containing the slot grid.

- **Canvas size**: `canvasH = screenH * 2/3`; `canvasW = canvasH * BASE_ASPECT`.
- **Art base size**: constants `BASE_W = 770`, `BASE_H = 768` are used to keep aspect consistent.
- **Grid rect** (as percentages of the background):
  - `GRID_X_PCT = 0.415` (left)
  - `GRID_Y_PCT = 0.182` (bottom)
  - `GRID_W_PCT = 0.508` (width)
  - `GRID_H_PCT = 0.62` (height)
- **Grid nudge** (offset the grid a little bit to correct position) (scaled to canvas):
  - `GRID_OFFSET_X_BASE = -18f` (slightly left)
  - `GRID_OFFSET_Y_BASE = -30f` (slightly down)
- **Grid**: 4 rows × 4 cols, padding scales with canvas height: `pad = GRID_PAD_BASE * (canvasH/BASE_H)`.

**Population rule:**
- Pull `InventoryComponent` from the **player entity**.
- `filled = min(inv.getTotalItemCount(), 16)`.
- First `filled` cells → **blank Container** (standing in for items with no icon yet).
- Remaining cells → **`empty_item.png`** `Image`.

> When item icons are implemented, replace the blank container with an `Image` using the item’s icon.

---

## Wiring the Player (Inventory data source)

### GameArea exposes a player getter
```java
public Entity getPlayer() { return player; }
```

In `MainGameScreen` (after `currentArea.create()`):
```java
// current area is currently not implement in the code yet
// But should be added after more levels are added
GameArea currentArea = new ForestGameArea(terrainFactory);
currentArea.create();
Entity player = currentArea.getPlayer();

pauseMenuDisplay = new PauseMenuDisplay(this, /* pass player to InventoryTab */);
```

---

## PauseMenuDisplay — Hooking Tabs
**File:** `components/pausemenu/PauseMenuDisplay.java`

The pause menu builds a stacked overlay with:

- a semi-transparent backdrop,
- a **tab bar** at the top,
- bottom action buttons,
- a centered `tabContent` area where the selected tab places its widget.

To show the Inventory tab UI, call:
```java
Actor ui = inventoryTab.build(skin);
tabContent.clear();
tabContent.add(ui).center(); // no expand/fill
```

Switching tabs updates `tabContent` accordingly.

---

## UpgradesTab & MapTab — Minimal templates
These tabs currently display only their background art at the same canvas size rule as Inventory. Example (pseudo):
```java
public class UpgradesTab implements InventoryTabInterface {
    private final Texture bgTex = new Texture(Gdx.files.internal("inventory-screen/upgrades-selected.png"));

    // base dimensions of upgrades-selected.png
    private static final float BASE_W = 770f;
    private static final float BASE_H = 768f;
    private static final float BASE_ASPECT = BASE_W / BASE_H;

    @Override
    public Actor build(Skin skin) {
        float screenH = Gdx.graphics.getHeight();
        float canvasH = screenH * (2f / 3f);
        float canvasW = canvasH * BASE_ASPECT;

        Image bg = new Image(new TextureRegionDrawable(new TextureRegion(bgTex)));
        bg.setScaling(Scaling.stretch);
        bg.setSize(canvasW, canvasH);

        Container<Image> centered = new Container<>(bg);
        centered.size(canvasW, canvasH);
        centered.align(Align.center);
        return centered;
    }
}
```

> Keep the same sizing/centering policy so all tabs align perfectly when switching.

---

## SettingsTab — Features
**File:** `ui/inventoryscreen/SettingsTab.java`

- **Master volume** & **Music volume** sliders with live % labels.
- **Key Bindings** viewer with click-to-rebind flow:
  - Click a binding button → shows “Press Key” → next key press assigns a pending binding (marked with `*`).
  - **Apply** applies the pending bindings: updates `Keymap`, writes into `UserSettings`, and saves (`UserSettings.set(settings, true)`).
---

## Unit Tests
### InventoryTab grid population
We test that the correct number of **empty slot images** appears given `getTotalItemCount()` on the inventory.

Key idea: filled slots render **blank**, empties render an **Image** backed by `empty_item.png`.

- **Empty inventory**: 16 empty images
- **5 items**: 11 empty images
- **Overflow (e.g., 100)**: 0 empty images
- **Null inventory**: 16 empty images

Example test scaffold (uses in-memory textures to avoid file IO):
```java
@Test
    @DisplayName("Partial inventory")
    void partiallyFilledInventoryCountsCorrectly() throws Exception {
        when(inventory.getTotalItemCount()).thenReturn(5); // 5 filled, 11 empty

        InventoryTab tab = new InventoryTab(player);
        replacePrivateTextures(tab, fakeBg, fakeSlot);

        Actor root = tab.build(null);

        int emptyImages = countImagesUsingTexture(root, fakeSlot);
        assertEquals(11, emptyImages, "Empty image count should be TOTAL - filled");
    }

    @Test
    @DisplayName("Full or overflow inventory")
    void fullInventoryShowsNoEmptySlots() throws Exception {
        when(inventory.getTotalItemCount()).thenReturn(100); // clamped to 16

        InventoryTab tab = new InventoryTab(player);
        replacePrivateTextures(tab, fakeBg, fakeSlot);

        Actor root = tab.build(null);

        int emptyImages = countImagesUsingTexture(root, fakeSlot);
        assertEquals(0, emptyImages, "No empty images when all slots are filled");
    }

    @Test
    @DisplayName("Null inventory component, all 16 cells are empty images")
    void nullInventoryGracefullyShowsEmpties() throws Exception {
        when(player.getComponent(InventoryComponent.class)).thenReturn(null);

        InventoryTab tab = new InventoryTab(player);
        replacePrivateTextures(tab, fakeBg, fakeSlot);

        Actor root = tab.build(null);

        int emptyImages = countImagesUsingTexture(root, fakeSlot);
        assertEquals(TOTAL_SLOTS, emptyImages);
    }

  // tinyTex(), swapTextures(), countImagesUsing() helpers omitted for brevity
}
