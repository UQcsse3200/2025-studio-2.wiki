# Codex System Testing Plan

## Goal

The goal is to ensure the correct functionality of the Codex System in it's entirety, which requires writing three unit tests for each of the main important classes it relies on:
- `CodexService`, which acts as a global service that maintains and manages the state of codex entries in the game.
- `CodexTerminalFactory`, a factory that returns an instance of a codex terminal entity, and holds a reference to the entry it should unlock.
- `CodexTerminalComponent`, a component that should be attached to codex terminal entities. It enables interaction with the terminal, allowing for certain properties about the terminal to be changed afterwards. It also unlocks the entry the terminal holds for the player.

## `CodexService`

### Setup

#### Dependencies:

- `Files`: Libgdx's interface for providing standard access to the filesystem. Rather than directly load a file, this functionality will be mocked by manually returning a file handle when a file is requested.
- `FileHandle`: Libgdx's class for representing a file or directory from the filesystem. Rather than directly read the contents of a handle, it will be mocked by returning an actual test string representing the file when attempting to read a handle as a string.
- `CodexService`: An instance of the service, which is being tested. The `ServiceLocator` is not required, as this is an isolated test.
- `CodexEntry`: The `CodexService` essentially handles a mapping of these objects. These objects are tested to ensure the service is working as intended.

### Test Cases

- `getEntryReturnsCorrectEntry`
    - **Purpose**: Verify that `getEntry()` with a valid ID returns a `CodexEntry` with correct parameters.
    - **Method**: Load a mock file with details for one entry. Use `getEntry()` to get the `CodexEntry` object using the ID.
    - **Expected Outcome**: The entry should not be null, and the title and text parameters should be equal to the values set in the mock file.

- `getEntryReturnsNull`
    - **Purpose**: Verify that calling `getEntry()` with an invalid ID returns `null`.
    - **Method**: Load an empty mock file. Use `getEntry()` to try and get a `CodexEntry` object with a non-existent ID.
    - **Expected Outcome**: The entry returned should be `null`.

- `getEntriesReturnsUnlocked`
    - **Purpose**: Verify that calling `getEntries(true)` returns a list of unlocked entries.
    - **Method**: Load a mock file containing valid details for two entries. Set exactly one of the entries to be unlocked.
    - **Expected Outcome**: Ensure the list returned is only of size 1, and that the entry which was set to be unlocked is present inside of it.

- `getEntriesReturnsAll`
    - **Purpose**: Verify that calling `getEntries(false)` returns a list of all entries.
    - **Method**: Load a mock file containing valid details for two entries. Set exactly one of the entries to be unlocked.
    - **Expected Outcome**: Ensure the list returned is only of size 2, and that each entry loaded is contained within it.

- `disposeClearesEntries`
    - **Purpose**: Verify calling `dispose()` clears the map containing all loaded entries.
    - **Method**: Load a mock file containing valid details for two entries, and then dispose the service.
    - **Expected Outcome**: Ensure the list returned by `getEntries()` is empty.

- `ignoresIncorrectlyFormatted`
    - **Purpose**: Ensure that an incorrectly formatted mock file (i.e. last entry is missing a required line) skips last entry
    - **Method**: Load a mock file with one entry, but don't include a line for the text contents.
    - **Expected Outcome**: Ensure the list returned by `getEntries()` is empty.

- `ignoresMissingDetails`
    - **Purpose**: Ensure that a mock file with an empty title/ID line causes the corresponding entry to be skipped.
    - **Method**: Load a mock file with three entries. One valid, one having an empty line for the title, and one having an empty line for the ID.
    - **Expected Outcome**: Verify the list returned by `getEntries()` is of size 1, and that only the valid entry was loaded.

## `CodexTerminalFactory`

### Setup

#### Dependencies:

- `PhysicsService`: The entity requires the `PhysicsService` be loaded for the collision component attached to it to not throw an error.
- `LightingService`: The entity requires the `LightingService` be loaded for the cone light attached to it to not throw an error. This is mocked as a stub as direct functionality is not tested.
- `ResourceService`: The entity requires the `ResourceService` be loaded for the texture attached to it to not throw an error. This is mocked as direct functionality is not tested.
- `CodexEntry`: All terminal entities must store a reference to a `CodexEntry` object.
- `Entity`: An entity instance that represents the terminal. This is what is being tested.

#### Before Each Test:

A PhysicsService instance is registered with the `ServiceLocator`, and the mocked `LightingService` and `ResoruceService` are also registered.

### Test Cases

- `createAddsComponents`
    - **Purpose**: Ensure that creating an instance of the terminal entry has all relevant components attached (`TextureRenderComponent`, `PhysicsComponent`, `ColliderComponent`, `CodexTerminalComponent`, `TooltipComponent`, `ConeLightComponent`).
    - **Method**: Create a terminal with a `CodexEntry` instance.
    - **Expected Outcome**: Ensure that `null` is not returned when using `getComponent()` for all components that should be present.

- `holdsCodexEntry`
    - **Purpose**: Ensure the correct `CodexEntry` is returned when creating a terminal with a given `CodexEntry` instance.
    - **Method**: Create a terminal with a `CodexEntry` instance.
    - **Expected Outcome**: Ensure the terminal has a `CodexTerminalComponent` and ensure that the codex entry held by this component is not null, and shares the same title and text as the one used to create the entity.

## `CodexTerminalComponent`

### Setup

#### Dependencies:

- `Entity`: An entity representing the terminal the `CodexTerminalComponent` is attached to.
- `CodexTerminalComponent`: The component itself, which is being tested.
- `CodexEntry`: The entry that is held by the component and it's associated entity.
- `TexureRenderComponent`: The texture of the entity. Required since we need to test whether interaction with the entity, enabled by this component, causes a change in texture.
- `ConeLightComponent`: The light emitted from the entity. Required since we need to test whether interaction with the entity, enabled by this component, causes this light to be disposed.
- `TooltipComponent`: The tooltip displayed when in proximity to the entity. Required since we need to test whether interaction with the entity, enabled by this component, causes this tooltip to be disposed.

#### Before Each Test:

1. A generic `CodexEntry` instance is created, and checked to ensure it is locked (not strictly mandatory since, by default, they are locked).
2. An instance of a `CodexTerminalComponent` is created.
3. Instances of a `TextureRenderComponent`, `ConeLightComponent` and `TooltipComponent` are mocked.
4. An entity representing the terminal with each of these components is created.

### Test Cases

- `interactingUnlocksEntryChangesState`
    - **Purpose**: Ensures that interacting with the terminal, when in range, unlocks the `CodexEntry` stored by the component and changes state of other components in the entity.
    - **Method**: A player entity is mocked, placed at the terminal's position and created. The player is set to be in range and the `"interact"` event is triggered.
    - **Expected Outcome**: The `CodexEntry` stored should have it's flag for unlock status (`isUnlocked`) be set to `true`. Additionally, Mockito is used to verify the a call to update the texture was made, and that the light and tooltip had their `dispose()` functions invoked.

- `interactingOutOfRangeDoesNothing`
    - **Purpose**: Ensures that interacting with the terminal, when out of range, doesn't do anything.
    - **Method**: A player entity is mocked, placed far away from the terminal's position and created. The player is set to be out of range and the "`interact`" event is triggered.
    - **Expected Outcome**: The `CodexEntry` stored should have it's flag for unlock status (`isUnlocked`) be set to `false`. Additionally, Mockito is used to verify that no calls to update the texture were made, and that the light and tooltip have not been disposed.

- `interactingMultipleTimesDoesNothing`
    - **Purpose**: Ensures that, after exactly one valid valid interaction, interacting with the terminal within range doesn't do anything.
    - **Method**: A player entity is mocked, placed at the terminal's position and created. The player is set to be in range and the "`interact`" event is triggered once. Then, the "`interact`" event is triggered once more.
    - **Expected Outcome**: After the first interaction, it is verified that the referenced `CodexEntry` has been unlocked. Mockito is ued to verify that the calls to update the texture and dispose the light and tooltip were called exactly once.

## `CodexTab`

### Setup

#### Dependencies:
- `Stage`: An entity representing a mocked stage in which actors are drawn to.
- `CodexService`: A mocked `CodexService` that returns a collection of codex entries.
- `CodexTab`: The UI tab that contains the actors for the codex, which is being tested.
- `Skin`: The UI skin for the entire UI. Needs to be configured somewhat.
- `PauseMenuDisplay`: The display component that the Codex tab is contained within. Needs to be mocked.

#### Before Each Test:
1. Mock an instance of the `PauseMenuDisplay` class.
2. Mock an instance of the `Stage` class.
3. Mock an instance of the `CodexService` class.
4. Return the mocked stage whenever the `getStage()` method is called from the mocked `PauseMenuDisplay` instance.
5. Create a bare-bones configuration for the UI skin.
6. Instantiate the codex tab class being tested.

### Test Cases
- `buildWithUnlocked`
    - **Purpose**: Test to see whether the codex tab is rendered with the correct widgets containing the correct values. Also verify the existence of widgets containing codex entry information for those that have been unlocked, assuming some are unlocked.
    - **Method**: Iterate through all tables in the returned `Table` object and check verify the existence of each label. Before this, add several entries to the codex service and marked them as unlocked.
    - **Expected Outcome**: Entries are present in correct order and all other UI has been rendered correctly.

- `buildNoUnlocked`
    - **Purpose**: Test to see whether the codex tab is rendered with the correct widgets containing the correct values. Also verify no codex entries were loaded, assuming none have been unlocked, and that a special text label saying to collect more is present
    - **Method**: Iterate through all tables in the returned `Table` object and check verify the existence of each label. Before this, add several entries to the codex service but do not mark them as unlocked.
    - **Expected Outcome**: No entries are present and all other UI has been rendered correctly. The presence of a special text label saying to collect some codex entries is present.

- `disposeNoError`
    - **Purpose**: Check that all UI elements created have been correctly disposed of after calling `dispose()` on the `CodexTab` instance.
    - **Method**: Build the `CodexTab` with `build()` and then call `dispose()`.
    - **Expected Outcome**: No exceptions were thrown after calling `dispose()`.