# Codex Terminal Entity

## Overview

Codex Terminal's are entities that can be placed around levels. This is done using a specialized factory named `CodexTerminalFactory` that generates an entity with the required components. They have the following properties:
- Do not collide with the player.
- Have rendered visuals (Terminal texture, cone light illuminating it).
- Has a tooltip telling the player to interact with it via the `TooltipComponent` ([see more](wiki/Tooltip-System)).
- Holds a reference to a [Codex Entry](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#codex-entry) object.
- Can be interacted with **exactly once** if the player is within suitable proximity via the `CodexTerminalComponent` ([see more](wiki/Codex-Terminal-Component)).
- Interacting sets the entry to be "unlocked", and updates visuals (new texture, cone light disposed), and disposes the tooltip.

**Note**: If the reference to the codex entry is `null`, the `TooltipComponent` and `CodexTerminalComponent` are never added to the entity as this would invoke a `NullPointerException`. This means that the terminal can never be interacted with or show a tooltip, so never pass in `null` values when creating a terminal.

## Usage

The workflow for adding terminal(s) to a level works as follows:
1. Ensure the `CodexService` has been [registered](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#registering-service--loading-entries) exactly once (this should be done early inside of `MainGameScreen`).
2. Inside of the `GameArea` you are working with, create a private, `void` method named `spawnTerminals()`, and call it inside of `loadEntities()`.
3. Inside of `spawnTerminals()`, create a terminal(s) by calling `CodexTerminalFactory.createTerminal()` with a reference to the [Codex Entry](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#codex-entry) object it requires. You will want to use the [Codex Service](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#accessing-entrys) to get these reference(s).
4. Spawn the terminal(s) by calling the `spawnEntityAt()` method, providing the coordinates you want to place it at.

**Example**:

```java
private void spawnTerminals() {
    // Assume the codex service stores two entries with ID's 'test1' and 'test2'
    Entity terminal1 = CodexTerminalFactory.createTerminal(ServiceLocator.getCodexService().getEntry("test1"));
    Entity terminal1 = CodexTerminalFactory.createTerminal(ServiceLocator.getCodexService().getEntry("test2"));
    spawnEntityAt(terminal1, new Gridpoint(0, 0), true, true);
    spawnEntityAt(terminal2, new Gridpoint(0, 2), true, true);
}
```

## Design Philosophy
Here are some notes for designing levels with codex terminals:
- Try to place 1-2 terminals per level.
- Terminal placements should be an **equal** mixture of hard to miss and hidden away.