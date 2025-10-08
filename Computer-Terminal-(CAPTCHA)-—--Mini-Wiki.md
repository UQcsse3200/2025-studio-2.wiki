## What it is
A simple in-game “are you human?” terminal. When the player interacts with a terminal entity, a full-screen overlay appears with a prompt, an image grid cut from a single spritesheet, and a Submit button. Selecting the correct tiles shows “VERIFIED.” and locks the grid. Wrong selections shake an error line.

## Main classes
**ComputerTerminalFactory** creates the animated terminal world entity (monitor sprite, collider, tooltip, `ComputerTerminalComponent`).  
**ComputerTerminalComponent** lives on each terminal entity. It listens for the player’s “interact” input while in range and tells the UI to open through the service. It also listens for captcha results and can react to success/failure.  
**ComputerTerminalService** is a tiny broadcaster that holds a reference to the UI entity and triggers `terminal:open|close|toggle` on it.  
**TerminalUiComponent** draws the overlay, renders the grid, tracks selection, validates on submit, emits a single `CaptchaResult` back to the terminal entity, and handles “VERIFIED.” and input locking.  
**CaptchaSpecLike**, **SpritesheetSpec**, **SimpleCaptchaBank** define the content model. The current implementation uses single-image spritesheets that are split into a grid.

## Wiring it up (UI)
Create the UI once on your “UI entity” alongside other HUD components and inject a bank.

    private void createUI() {
      Stage stage = ServiceLocator.getRenderService().getStage();

      Entity ui = new Entity()
          .addComponent(new InputDecorator(stage, 10))
          .addComponent(new PerformanceDisplay())
          .addComponent(new MainGameActions(this.game))
          .addComponent(new PauseMenuDisplay(this, game))
          .addComponent(new DeathScreenDisplay(this, game))
          .addComponent(new PauseInputComponent(this))
          .addComponent(new TerminalUiComponent(this)
              .setCaptchaBank(buildCaptchaBank())); // your bank

      ServiceLocator.getEntityService().register(ui);
      ServiceLocator.getComputerTerminalService().registerUiEntity(ui);
    }

Example bank using spritesheets:

    private SimpleCaptchaBank buildCaptchaBank() {
      SimpleCaptchaBank bank = new SimpleCaptchaBank();

      bank.add(new SpritesheetSpec(
          "images/puzzles/waldo_4x4.png",
          4, 4,
          Set.of(3),
          "Where’s Waldo? Select the tile he’s in."
      ));

      bank.add(new SpritesheetSpec(
          "images/puzzles/whichTutor_1x2.png",
          1, 2,
          Set.of(0),
          "Which tutor is way better?"
      ));

      return bank;
    }

## Wiring it up (world)
Create terminals with the factory and drop them in your area. The component takes care of range checking and opening the UI via the service.

    Entity terminal = ComputerTerminalFactory.createTerminal();
    gameArea.spawnEntityAt(terminal, x, y);

Inside `ComputerTerminalComponent` you can react to the outcome:

    @Override
    public void create() {
      entity.getEvents().addListener("terminal:captchaResult", (CaptchaResult r) -> {
        if (r.success()) {
          // unlocked path, door open, etc.
        } else {
          // optional: hint, SFX, analytics
        }
      });
    }

## How the spritesheet puzzles work
We use one big image per puzzle and split it evenly.

- `SpritesheetSpec.texturePath` is the single PNG.  
- `rows` and `cols` define the grid.  
- `correct` is the set of 0-based tile indices (row-major).  
- `prompt` is shown above the grid.

`TerminalUiComponent` loads the texture, splits it into `TextureRegion[][]` using `TextureRegion.split`, builds a Scene2D table of tiles, and overlays a thin blue border on selected cells.

## Events and flow
Player enters range → presses interact → `ComputerTerminalComponent` calls `ComputerTerminalService.open(entity)` → UI receives `terminal:open` with the terminal entity, picks a random spec from the bank, and shows the overlay.  
On Submit the UI computes `selected.equals(correct)` and emits a single `CaptchaResult` to the same terminal entity via `terminal:captchaResult`.  
On success the UI writes “VERIFIED.”, disables further clicks, and keeps the overlay up until closed by game logic.

## Useful UI knobs (in `TerminalUiComponent`)
- `CANVAS_SCALE` changes overall overlay size.  
- `GRID_SCALE` changes the grid rect size.  
- `GRID_GAP` is the spacing between tiles.  
- `IMAGE_OVERSCAN_PX` can slightly oversize images for a tighter look.

## Adding a new puzzle
- Add the image to your assets.  
- Create a `SpritesheetSpec` with its path, grid size, and the correct indices.  
- Append it to `SimpleCaptchaBank` in `buildCaptchaBank()`.

## Tests (headless)
- `ComputerTerminalComponentTest` verifies in-range opens and out-of-range doesn’t.  
- `TerminalUiComponentHeadlessTest` builds a 1×2 spritesheet, clicks the correct tile, submits, asserts the `CaptchaResult.success == true` and that the grid becomes untouchable.

These tests run with a headless backend, mocked `Batch` for `Stage`, and mocked `ResourceService` and `RenderService` so no GL is needed.