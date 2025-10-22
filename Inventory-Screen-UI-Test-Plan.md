Inventory Screen UI — Test Plan

---

## 1) Scope & Goals

This plan validates the **Inventory Screen** portion of the Pause Menu, covering three *gameplay-linked* tabs and their UI behavior:

- **InventoryTab** — 4×4 item grid, per‐instance rendering, selection highlight, tab/close hotspots.
- **UpgradesTab** — character layering (player, jetpack/glider/dash), tab/close hotspots.
- **ObjectivesTab** — vertical banner list per objective instance, tab/close hotspots.

> **Out of scope (covered elsewhere):**
> - **Settings** and **Codex** are **meta/system tabs** (not tied to the inventory model). They are validated in their own pages. Mentioned here only for tab navigation context.

Primary objectives:
- Correct **population rules** from player data (`InventoryComponent` bags/maps).
- Correct **visual semantics** (empty vs filled vs highlight; layering; banners).
- Safe behavior for **edge cases** (null inventory, unknown IDs, counts > capacity).
- Functional **interactions** (close area, tab hotspots) without graphics context.

---

## 2) Test Environment

- **Frameworks**: JUnit 5, Mockito, `@ExtendWith(GameExtension.class)`.
- **Platform**: Headless tests (no GL context) — all textures stubbed with **2×2 RGBA in-memory** `Texture`s.
- **Dependencies mocked**:
  - `MainGameScreen`, `GameArea`, `Entity`, `InventoryComponent`.
- **No file I/O**: All art references replaced via reflection with in-memory textures.

---

## 3) Data & Stubbing Conventions

- **Inventory bag** (`getInventory()`): `Map<String,Integer>`, flattened per instance (capped to 16).
  - Qualified IDs: `"key:door"` ⇒ base `"key"`.
  - Unknown items render **border‐only** (no icon).
- **Upgrades bag** (`getUpgrades()`): `"jetpack"`, `"glider"`, `"dash"` booleans via count>0.
  - Priority: **jetpack > glider** (underlay). Dash overlays independently.
- **Objectives bag** (`getObjectives()`): each instance renders a banner; unknown IDs skipped.

---

## 4) Coverage Matrix (What we test)

| Area | Behavior | InventoryTabTest | UpgradesTabTest | ObjectivesTabTest |
|---|---|---:|---:|---:|
| Population: empty | All grid cells empty / no banners | ✅ | — | ✅ |
| Population: partial | Per-instance counts respected | ✅ | — | ✅ |
| Population: overflow | Clamped to capacity (16 for grid) | ✅ | — | — |
| Null safety | Null `InventoryComponent` doesn’t crash | ✅ | ✅ | ✅ |
| Unknown IDs | Render border-only / skip appropriately | ✅ | ✅ (ignored) | ✅ (skipped) |
| Qualifiers | `"key:door"` → `"key"` | ✅ | — | — |
| Selection highlight | On filled cell | ✅ | — | — |
| Selection highlight | On empty cell | ✅ | — | — |
| Selection disabled | No highlight drawn | ✅ | — | — |
| Refresh behavior | Highlight moves on `refreshGrid()` | ✅ | — | — |
| Layering | Player always on top, underlays/overlays | — | ✅ | — |
| Tab hotspots | Inventory/Upgrades/Objectives switch | ✅ | ✅ | ✅ |
| Close hotspot | Unpauses (if paused) & hides UI | ✅ | ✅ | ✅ |

---

## 5) Test Cases (Executable Summary)

### InventoryTab — Grid & Highlight

1. **Empty inventory → 16 empties**  
   _Expect_: 16 `empty-item` images, 0 item-slot borders.

2. **Partial inventory: 5 keys → 5 filled, 11 empty**  
   _Expect_: item-slot border count = 5; empties = 11.

3. **Overflow: 100 keys → 16 filled, 0 empty**  
   _Expect_: filled = 16; empties = 0.

4. **Null inventory component → 16 empties**  
   _Expect_: empties = 16; safe behavior.

5. **Multiple items flatten**: `key=2, door=1` → 3 filled, 13 empty.  
   _Note_: `door` maps to key icon.

6. **Unknown items border-only**: `mystery=3`  
   _Expect_: 3 filled borders, 0 key icons used for unknown.

7. **Qualified IDs use base**: `key:door=2` → behaves like 2 keys.

8. **Highlight on FILLED**: inv `key=2`, nav selects (0,1)  
   _Expect_: exactly one highlight on slot index 1.

9. **Highlight on EMPTY**: inv empty, nav selects (3,3)  
   _Expect_: exactly one highlight on index 15.

10. **Highlight disabled**: nav disabled  
    _Expect_: 0 highlights.

11. **`refreshGrid()` moves highlight**: change nav selection, call refresh.  
    _Expect_: still exactly one highlight at new location.

12. **Close button toggles paused & hides**  
    _Expect_: `togglePaused()` and `togglePauseMenu(any)` invoked appropriately.

### UpgradesTab — Layering & Hotspots

1. **No upgrades**  
   _Expect_: player only.

2. **Jetpack only**  
   _Expect_: player + jetpack underlay.

3. **Glider only**  
   _Expect_: player + glider underlay.

4. **Jetpack & Glider**  
   _Expect_: **jetpack wins**, glider suppressed.

5. **Dash**  
   _Expect_: player + dash overlay.

6. **Unknown upgrades**  
   _Expect_: ignored; player still renders.

7. **Null inventory**  
   _Expect_: safe; player renders only.

8. **Close button behavior**  
   _Expect_: unpause if paused and hide pause UI (Inventory tab).

9. **Tab hotspots**  
   _Expect_: clicking Inventory / Objectives calls `togglePauseMenu(INVENTORY/OBJECTIVES)`.

### ObjectivesTab — Banner List & Hotspots

1. **Empty objectives**  
   _Expect_: 0 banners.

2. **Single type**: `door=1`  
   _Expect_: 1 door banner; others 0.

3. **Multiple types**: `dash=1, glider=2, jetpack=1, keycard=1`  
   _Expect_: counts match per instance.

4. **Unknown IDs**  
   _Expect_: skipped; known IDs still render.

5. **Null inventory**  
   _Expect_: safe; 0 banners.

6. **Close button behavior**  
   _Expect_: unpause if paused and hide pause UI (Inventory tab).

7. **Tab hotspots**  
   _Expect_: clicking Inventory / Upgrades calls `togglePauseMenu(INVENTORY/UPGRADES)`.

---

## 6) Automation Design Notes

- **No GL / Headless**: Replace all `Texture` fields (bg, slot, item icons, highlight, player/pack/glider/dash, objective banners) with **2×2** RGBA textures via reflection to avoid disk and OpenGL.
- **Counting strategy**:
  - **Images by Texture Identity**: Walk the Scene2D tree, collect `Image` actors, compare `TextureRegionDrawable#getRegion().getTexture()` by object identity to the stubbed textures.
  - **Highlight count**: Same as above using the injected highlight texture.
- **Input simulation**:
  - Build `InputEvent touchDown`/`touchUp` and iterate `InputListener`s. Call `touchUp` **only if** `touchDown` returned `true` (mirrors `ClickListener` semantics).
- **Navigation**: Mock `InventoryNavigationComponent` to drive selection states; verify `refreshGrid()` moves highlight.

---

## 7) Execution & Pass/Fail Criteria

- **Execute** via Gradle/JUnit in CI:
  ```
  ./gradlew test --tests "*InventoryTabTest" --tests "*UpgradesTabTest" --tests "*ObjectivesTabTest"
  ```
- **Pass**: All assertions satisfied; no resource leaks (textures disposed in `@AfterEach`).
- **Fail**: Any incorrect counts (empties/filled/highlights/banners), missed calls (`togglePaused`, `togglePauseMenu`), or NPEs for null inventory.

---

## 8) Regression Checklist

- Grid respects **16‐cell capacity** after any internal refactor.
- Base-ID resolution still applied (`"key:door"` ⇒ `"key"`).
- Unknown items **never** pull a valid icon texture.
- Upgrades priority: **jetpack > glider**; dash independent.
- Objectives skip unknown IDs; counts remain per‐instance.
- Close & tab hotspots maintain names: `"closeButton"`, `"tab:INVENTORY"`, `"tab:UPGRADES"`, `"tab:OBJECTIVES"`.

---

## 9) Risks & Mitigations

- **UI structure changes** (e.g., replacing `Image` with custom actors) may break texture counting.  
  → _Mitigation_: add adapter helpers or stable test hooks (e.g., `data-*` style names).
- **Field renames** break reflection swaps.  
  → _Mitigation_: centralize `replacePrivateTextures(...)` helpers and keep them updated alongside code changes.
- **New items/upgrades/objectives** added later.  
  → _Mitigation_: extend maps in tests; ensure unknown‐ID behavior still valid.

---

## 10) Maintenance Notes

- Keep test texture injection helpers in **one place** per test file (already done).
- Dispose all created textures in `@AfterEach`.
- If the highlight visual changes implementation, expose a **stable identifier** or flag for tests rather than relying on texture identity.

---

## 11) References

- **Production code**: `com.csse3200.game.ui.inventoryscreen.*`
- **Pause menu host**: `com.csse3200.game.components.pausemenu.PauseMenuDisplay`
- **Player data**: `com.csse3200.game.components.player.InventoryComponent`
- **Navigation**: `com.csse3200.game.components.inventory.InventoryNavigationComponent`
- **Wiki pages**:  
  - [Pause Menu](Pause-Menu)  
  - [Inventory UI](InventoryScreen-UI)  