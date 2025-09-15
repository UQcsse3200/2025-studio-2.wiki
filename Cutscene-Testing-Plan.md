# Cutscene Testing Plan
## Goal
We intend to test the `CutsceneArea` class' functionality by writing two unit testing classes for the two component's it uses:
- The `CutsceneDisplay` component, which manages UI functionality for the cutscene when attached to an entity
- The `CutsceneReaderComponent` component, which handles reading and parsing the script file that the `CutsceneArea` is initialized with.

In both components, we aim to test for desired functionality and proper handling of edge cases or invalid inputs/state.

## `CutsceneReaderComponent`
### Setup
**Dependencies:**
- `Files`: Libgdx's interface for providing standard access to the filesystem. Rather than directly load a file, this functionality will be mocked by manually returning a file handle when a file is requested.
- `FileHandle`: Libgdx's class for representing a file or directory from the filesystem. Rather than directly read the contents of a handle, it will be mocked by returning an actual test string representing the file when attempting to read a handle as a string.
- `CutsceneReaderComponent`: An actual instance of the component being tested.

**Before Each Test:**
1. `Mockito` returns a mock file handle whenever attempting to read a file handle referenced by a dummy string.
2. When the mocked file handle is read as a string, a test string for each unique test is substituted instead using `Mockito`.
### Test Cases
* `validScriptParsesCorrectly`
  * **Purpose:** Verifies that a valid script file should be parsed without error.
  * **Method:** Call the `create()` method to perform read. Then, check each text box from `getTextBoxes()` has the correct text and background parameters set.
  * **Expected Outcome:** The list of text boxes created should not be null, contain at least one element. Each text box should have it's order preserved from the read, and have the correct associated background and text.

* `emptyFileHandled`
  * **Purpose:** Verify that the empty file exception is properly handled inside of the reader.
  * **Method:** Pass in an empty string to the reader, then assert that an exception was never thrown and that the text box list remains empty.
  * **Expected Outcome:** The text box list should be empty, and no error should stop the program.

* `firstLineNotCommandHandled`
  * **Purpose:** Verify that passing in a file where the first line does not contain a command to set the initial background is handled.
  * **Method:** Pass in a single line string which does not begin with the command character and check for caught exceptions and the text box list.
  * **Expected Outcome:** The text box list should be empty, and no error should stop the program.

* `textBoxUsesMostRecentBackground`
  * **Purpose:** Verify that passing in a file where a background is set twice in succession does not result in an invalid text box list after parsing.
  * **Method:** Pass in a string with two lines being a command to set the background in succession. Check the status of the text box list, and verify the line of text preceding the last command uses *that* background.
  * **Expected Outcome:** The text box list is neither empty nor null, and the text box with the text following the last command line in the successive chain of command lines uses the background set by the *last* command line.

* `emptyTextBoxListForOnlyCommands`
  * **Purpose:** Ensure that a text file with only commands results in an empty list of text boxes.
  * **Method:** Pass in a test string containing lines only beginning with the command character.
  * **Expected Outcome:** The text box list should be empty.

## `CutsceneDisplay`
### Setup
**Dependencies:**
- `GameArea`: The `GameArea` that holds the entity this component is attached to needs to be mocked in order to attach a listener for the "CutsceneFinished" event.
- `ResourceService`: The resource service needs to be mocked in order to return a dummy texture for the background when it is invoked to retrieve a specific file.
- `RenderService`: The render service needs to be mocked in order to retrieve the mocked `Stage` used for drawing the UI widgets.
- `Stage`: The stage in which all UI widgets (actors) will be rendered to needs to be mocked in order to capture any actors that are drawn such that they can be evaluated for correctness in each test.
- `CutsceneDisplay`: An actual instance of the component that is being tested.

**Before Each Test:**
1. When retrieving the stage from the mocked render service, `Mockito` returns the mocked stage instead.
2. When retrieving any texture asset from the mocked resource service, `Mockito` returns a dummy texture instead.
3. The mocked resource and render services are registered with the `ServiceLocator`.
4. A list of text boxes is generated with example text and background paths (this is the outcome of the `CutsceneReaderComponent`).
5. A new `CutsceneDisplay` object is created for testing with the list of text boxes and game area reference.

### Test Cases
* `createBuildsUI`
  * **Purpose**: Verifies that when the component gets created, a `Stack` containing all UI components is added to the stage.
  * **Method**: Invokes the `create()` method and tests checks if the first background is loaded. Then, check the UI was added to the stage.
  * **Expected Outcome**: A new asset was added to the resource service following `create()`. Also, the `Stack` object was added to the stage.

* `buttonClickProgressesCutscene`
  * **Purpose:**: Clicking the next button on the UI for the first time loads the next text box.
  * **Method:**: Invoke `create()`. Verify the `Stack` was added to the stage, and then fire the "ChangeListener" event on the button to simulate a button click.
  * **Expected Outcome**: After clicking the button, a new image should be loaded into the resource service.

* `buttonClickFinishesCutscene`
  * **Purpose:**: Clicking the next button on the UI for the final text box fires the event signalling the cutscene ended.
  * **Method:**: Invoke `create()`. Verify the `Stack` was added to the stage, and then fire the "ChangeListener" event on the button on each text box.
  * **Expected Outcome**: After clicking the button for the final time, the "cutsceneFinished" event should fire.