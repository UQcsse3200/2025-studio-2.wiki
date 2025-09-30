# Codex Service

## Overview

The Codex Service is responsible for managing all [Codex Entries](#codex-entry) in the game world. It is able to create a mapping of all entries to some unique ID inside of a hash map through a file read, and provides methods for accessing all entries as a list, or accessing a single entry from the map.

Like any other service, the Codex Service can be accessed globally in any other class, and should only have one instance at any given time.

## Codex Entry

Entries in the codex are handled as a record-type class named `CodexEntry`. They have three parameters: a title for the entry (`String`), the text content of the entry (`String`) and a flag determining if it's unlocked (`boolean`).

There are also some getter/setter methods for safely managing these parameters, which you may see in the [UML Diagram](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-System-UML-Diagram) depicting the Codex System.

You should never directly create a `CodexEntry` object. This is because there will be no way to add it to the `CodexService` to be managed! Instead, [write a codex entry](../wiki/Writing-Codex-Entries) inside of a special file that the service can read.

Note that an entry cannot be locked after being unlocked by the player