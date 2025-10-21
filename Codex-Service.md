# Codex Service

## Overview

`CodexService` is responsible for managing all [Codex Entries](#codex-entry) in the game world. It is able to create a mapping of all entries to some unique ID inside of a hash map through a file read, and provides methods for accessing all entries as a list, or accessing a single entry from the map.

Like any other service, the Codex Service can be accessed globally in any other class, and should only have one instance at any given time.

## Codex Entry

Entries in the codex are handled as a record-type class named `CodexEntry`. They have four parameters: a title for the entry (`String`), the text content of the entry (`String`), a flag determining if it's unlocked (`boolean`), and a index representing how many entries have been collected prior to it (`int`). This index is specifically important for encoding the order in which entries have been collected.

There are also some getter/setter methods for safely managing these parameters, which you may see in the [UML Diagram](../wiki/Codex-System-UML-Diagram) depicting the Codex System.

You should never directly create a `CodexEntry` object. This is because there will be no way to add it to the `CodexService` to be managed! Instead, [write a codex entry](../wiki/Writing-Codex-Entries) inside of a special file that the service can read.

Note that an entry cannot be locked after being unlocked by the player

## `CodexService` Usage

### Registering Service & Loading Entries

Preferably, the service should be registered in `MainGameScreen` along with most other services used by the game. This is how it is currently done!

Simply access the static `ServiceLocator` class and call the `registerCodexService()` method with an instance of `CodexService`.

```java
ServiceLocator.registerCodexService(new CodexService());
```

**Note**: besides registering the service, this method has the side effect of loading all entries from a special file named `codex-entries.txt` in the resources root. More information about this process is detailed [here](https://github.com/UQcsse3200/2025-studio-2/wiki/Writing-Codex-Entries#usage).

### Accessing Entry(s)

The Codex Service provides methods for safely accessing it's map of all entries such that you cannot accidentally modify it. There are two methods available:

#### `getEntries()`

- This converts the map to an `ArrayList` of `CodexEntry` objects.
- This method is used to display all unlocked entries in the player's codex.
- The entry takes a `boolean` named `unlockedEntry` for determining if locked entries should be filtered.
- The returned array is always sorted by the order in which a player has unlocked codex entries.

**Example**:

```java
// Prints the title and text contents of each **unlocked** entry
for (CodexEntry entry : ServiceLocator.getCodexService().getEntries(true)) {
    System.out.println(entry.getTitle());
    System.out.println(entry.getText());
}
```

#### `getEntry()`

- Accesses the Codex Service's map with a specified key.
- Returns the entry with the matching key, or `null` if there is no entry with the key.
- If attempting to access an invalid key, an error is logged to the console.

**Example**:

```java
// Print title and text content of entry with id 'test' - assume it exists
CodexEntry entry = ServiceLocator.getCodexService().getEntry("test");
System.out.println(entry.getTitle());
System.out.println(entry.getText());
```