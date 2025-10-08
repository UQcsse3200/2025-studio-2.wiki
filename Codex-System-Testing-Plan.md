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
    - **Purpose**:
    - **Method**:
    - **Expected Outcome**:

- `getEntryReturnsNull`
    - **Purpose**:
    - **Method**:
    - **Expected Outcome**:

- `getEntriesReturnsUnlocked`
    - **Purpose**:
    - **Method**:
    - **Expected Outcome**:

- `getEntriesReturnsAll`
    - **Purpose**:
    - **Method**:
    - **Expected Outcome**:

- `disposeClearesEntries`
    - **Purpose**:
    - **Method**:
    - **Expected Outcome**:

- `ignoresIncorrectlyFormatted`
    - **Purpose**:
    - **Method**:
    - **Expected Outcome**:

- `ignoresMissingDetails`
    - **Purpose**:
    - **Method**:
    - **Expected Outcome**:

## `CodexTerminalFactory`

### Setup

#### Dependencies:

#### Before Each Test:

### Test Cases

## `CodexTerminalComponent`

### Setup

#### Dependencies:

#### Before Each Test:

### Test Cases