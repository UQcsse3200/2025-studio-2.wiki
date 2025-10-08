# Terminal CAPTCHA System – Test Plan

## Goal
Ensure the Non-Bot Verification flow works end-to-end:
- Puzzles load from spritesheets
- Grid tiles toggle and preserve aspect
- Submit validates selection, shows feedback, and locks the grid on success
- Results are emitted to the owning terminal
- The service opens/closes/toggles reliably

---

## `SimpleCaptchaBank`

### Dependencies
- `SimpleCaptchaBank` (under test)
- `Random` (seeded)

### Test Cases

- `addAndRandom_withSeed_returnsDeterministic`  
  **Purpose:** Confirm deterministic selection with a fixed seed.  
  **Method:** Seed `Random(1234)`, add 3–5 specs, call `random(rng)` multiple times, record sequence.  
  **Expected Outcome:** Same spec sequence on every run.

- `random_onEmpty_throws`  
  **Purpose:** Guard against misuse when no specs are present.  
  **Method:** New bank, call `random(new Random())`.  
  **Expected Outcome:** `IllegalStateException`.

---

## `SpritesheetSpec` / `CaptchaSpecLike`

### Dependencies
- `SpritesheetSpec` (under test)

### Test Cases

- `recordValues_passThrough`  
  **Purpose:** Validate immutable data.  
  **Method:** Construct with known values; read all getters.  
  **Expected Outcome:** All getters match inputs; `source()==SPRITESHEET`.

- `indexing_rowMajor_documented`  
  **Purpose:** Lock in tile indexing convention.  
  **Method:** Document zero-based row-major; if you add a helper, assert sample indices map as expected.  
  **Expected Outcome:** Convention is enforced by the helper or docs test.

---

## `TerminalUiComponent` (logic/UI behaviour)

### Dependencies
- `RenderService` with a real `Stage`
- `ResourceService` (mocked) returning:
  - `images/terminal_bg.png`, `images/terminal_bg_blue.png`
  - a fake spritesheet `Texture` of known size (e.g., 800×800 for 4×4; 600×300 for 1×2)
- `SimpleCaptchaBank` with one `SpritesheetSpec`
- `Entity` to act as the current terminal

### Test Cases

- `open_buildsGrid_expectedTileCount`  
  **Purpose:** Grid renders correct number of tiles.  
  **Method:** Open with 4×4 spec.  
  **Expected Outcome:** 16 selectable tiles exist.

- `tileClick_togglesSelectionAndBorder`  
  **Purpose:** Verify toggle visuals/state.  
  **Method:** Click same tile twice.  
  **Expected Outcome:** First click selected + border visible; second click deselected + border hidden.

- `submit_incorrect_showsError_doesNotLock`  
  **Purpose:** Wrong answers don’t lock the grid.  
  **Method:** Select wrong set; click submit.  
  **Expected Outcome:** Error label contains “That’s not quite right”; `gridTable.getTouchable()==Touchable.enabled`.

- `submit_correct_showsVerified_andLocks`  
  **Purpose:** Success path feedback + lock.  
  **Method:** Select exact `correct` set; submit.  
  **Expected Outcome:** Label reads “VERIFIED.”; `gridTable.getTouchable()==Touchable.disabled`.

- `submit_emitsCaptchaResult`  
  **Purpose:** Result event contains truth and selections.  
  **Method:** Attach listener to the terminal for `"terminal:captchaResult"`, submit wrong then right.  
  **Expected Outcome:** Two events: first `success=false`, second `success=true`; `selected` matches user choice; `correct` matches spec.

- `reopen_resetsState`  
  **Purpose:** New puzzle starts clean.  
  **Method:** Achieve success, close, open.  
  **Expected Outcome:** `verified=false`, selections cleared, label empty, grid touchable.

- `spritesheet_1x2_preservesAspect_noWarp`  
  **Purpose:** Ensure non-square sheets don’t stretch.  
  **Method:** Use 600×300 (1×2) sheet; inspect image actors’ width/height ratio via `getPrefWidth/Height`.  
  **Expected Outcome:** Ratios match source aspect within tolerance.

---

## `ComputerTerminalService`

### Dependencies
- `ComputerTerminalService` (under test)
- `Entity` acting as UI owner (spied/mocked)

### Test Cases

- `open_withoutUiRegistered_noCrash`  
  **Purpose:** Defensive behaviour.  
  **Method:** Call `open(anyEntity)` before `registerUiEntity()`.  
  **Expected Outcome:** No exception (log optional).

- `register_andOpen_emitsOpenEvent`  
  **Purpose:** Wiring to UI.  
  **Method:** `registerUiEntity(ui)`, attach listener for `"terminal:open"`, call `open(terminal)`.  
  **Expected Outcome:** Event fired with `terminal`.

- `close_emitsCloseEvent` and `toggle_emitsToggleEvent`  
  **Purpose:** Remaining API works.  
  **Method:** Attach listeners; invoke methods.  
  **Expected Outcome:** Matching events fire.

---

## `ComputerTerminalComponent`

### Dependencies
- Terminal `Entity` with `ComputerTerminalComponent` and a collider
- Player `Entity` with collider
- `ComputerTerminalService` (mocked in `ServiceLocator`)

### Test Cases

- `interact_inRange_callsServiceOpen`  
  **Purpose:** Open only when close.  
  **Method:** Place player within 0.8f on both axes; trigger `"interact"` on player.  
  **Expected Outcome:** `service.open(terminal)` called once.

- `interact_outOfRange_doesNothing`  
  **Purpose:** Ignore when far.  
  **Method:** Place player beyond threshold; trigger.  
  **Expected Outcome:** Service not called.

- `handlesCaptchaResult_events`  
  **Purpose:** Listener stability.  
  **Method:** Fire `"terminal:captchaResult"` with success and failure payloads.  
  **Expected Outcome:** No exceptions; optional log assertions.

---

## Integration Smoke Tests

- `endToEnd_4x4_correctFlow`  
  **Purpose:** Full path sanity.  
  **Method:** Wire bank(4×4) + UI + service + terminal component; open; select correct; submit.  
  **Expected Outcome:** “VERIFIED.” shown, grid locked, success event emitted.

- `endToEnd_1x2_rightTileSuccess`  
  **Purpose:** Non-square sheet flow.  
  **Method:** Bank(1×2, correct=1), open; select right tile; submit.  
  **Expected Outcome:** Success as above.

---

## Notes
- Indexing is zero-based, row-major (left→right, then top→bottom).
- Spritesheets should be evenly divisible by `rows` × `cols`.
- Seed `Random` in tests for determinism.
- Prefer asserting component state/events over pixel comparisons to avoid UI flakiness.