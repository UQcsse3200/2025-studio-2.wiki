## `TutorialFactory` Test Plan

1.  **`shouldCreateJumpTutorial()`**
  * **If:** `Keymap.getActionKeyCode("PlayerJump")` returns `Input.Keys.SPACE`.
  * **When:** `TutorialFactory.createJumpTutorial()` is called.
  * **Then:** An `Entity` is created with `"images/tutorials/jump.png"` and `"Space"`.


2.  **`shouldCreateDoubleJumpTutorial()`**
  * **If:** `Keymap.getActionKeyCode("PlayerJump")` returns `Input.Keys.SPACE`.
  * **When:** `TutorialFactory.createDoubleJumpTutorial()` is called.
  * **Then:** An `Entity` is created with `"images/tutorials/double_jump.png"` and `"Space"`.

3.  **`constructorShouldBePrivateAndThrow()`**
  * **Purpose:** Ensure the factory cannot be instantiated.

---

## `TutorialComponent` Test Plan

1.  **`createShouldLoadAndConfigureFont()`**
  * **Purpose:** Ensure the component correctly initializes its font.
  * **Method:** Construct the component and call `create()`, using a `MockedConstruction` of `Skin`.

2.  **`drawShouldRenderImageAndText()`**
  * **Purpose:** Verify that both the image and the text are drawn correctly.
  * **Method:** Create a component, inject a mock `BitmapFont`, set the entity's position and scale.
  * **Then:**: Call `draw()` with a mock `SpriteBatch`, then ensure that
    * `batch.draw()` is called for the texture with correct params.
    * `font.getData().setScale()` is called with the correct value.
    * `font.draw()` is called with correct params.

3.  **`drawShouldNotRenderTextIfFontIsNull()`**
  * **Purpose:** Ensure no `NullPointerException` occurs if the font is not loaded.
  * **Method:** Create the component but do not call `create()` (to keep font as `null`).
  * **Then:** Call `draw()`

4.  **`disposeShouldDisposeSkinResource()`**
  * **Purpose:** Ensure the `Skin` resource is disposed of.
  * **Method:** Create a component, manually inject a mock `Skin`
  * **Then:** Ensure `skin.dispose()` is called.