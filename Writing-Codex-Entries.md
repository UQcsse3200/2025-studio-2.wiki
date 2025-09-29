# Writing Codex Entries

## Overview

The title and text contents of an entry in the codex are not defined in code, but in a single text file. At runtime, the [Codex Service](../wiki/Codex-Service) is responsible for reading this file and parsing it, generating a map containing [Codex Entries](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#codex-entry) with a text, title and completion status.

These entries can be associated with a [Codex Terminal Entity](../wiki/Codex-Terminal-Entity), allowing the entry to be unlocked upon interacting with it.

## Usage

Writing [Codex Entries](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#codex-entry) requires utilizing a special formatting inside of `codex-entries.txt` (found at the top-level of the resource root).

Entries are read in by iterating over the file three lines at a time. Each line is interpreted as:

- **Line 1**: The unique ID for the codex entry
    - This is saved as a string and is used to look up the entry in a map stored by the [Codex Service](../wiki/Codex-Service).
- **Line 2**: The title of the entry
    - This is the title of the codex in the codex menu and is considered a string.
- **Line 3**: The text contents of the entry
    - This is a short paragraph containing the actual text content being conveyed to a player.

### Example

The following file, named `codex-entries.txt` and stored in the resources root, is a valid entry file that creates three entries to be stored by the [Codex Service](../wiki/Codex-Service):
```
my-cool-entry
My very cool entry
This is a cool entry I have written. It's a very short paragraph, as you can see.
even-cooler-entry
This entry is even cooler
This entry is cooler than the previous one. It's also a short paragraph!
most-cool-entry
The coolest entry
This is the coolest entry, ever.
```

## Limitations & Other Notes
- **The entry file's line count should always be divisible by three**.
    - Otherwise, one or more entries will not have exactly three lines to read.
- **Do not use empty lines between entries**.
    - Empty lines are still parsed - meaning you will incorrectly read one entry's parameters as an empty string and offset all subsequent lines from their intended parameter.
- **ID's must be unique**.
    - Entries are stored in a Hash Map, and the ID is used to retrieve a specific entry. Therefore, two entries with the same ID cannot be stored in the map, causing unpredictable behavior.
- **Do not break up lines into multiple lines**.
    - Breaking up one line, such as one containing text contents, will cause some lines to be read as the wrong parameters and offsets subsequent lines. Please try to write entries that are no bigger than one paragraph, and use line wrapping in your editor to increase readability.