# Codex Terminal Component

## Overview

The `CodexTerminalComponent` is a special component that is intended to be used for [Codex Terminal Entities](../wiki/Codex-Terminal-Entity). It is responsible for:
- Allowing the player to "interact" with the entity when they are within proximity.
- Set the entity's reference to a [Codex Entry](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#codex-entry) to "unlocked" upon a successful interaction.

The interaction can only occur once. Other side effects of interaction include removing the entity's light and tooltip component, as well as updating it's texture.

## Usage

This component should only ever be added to [Codex Terminals](../wiki/Codex-Terminal-Entity), so this component is only ever attached inside the corresponding factory for these entities. This is done by first ensuring the [Codex Entry](https://github.com/UQcsse3200/2025-studio-2/wiki/Codex-Service#codex-entry) reference is not `null`, and then by adding an instance of the component, passing in the codex entry, as well.

**Example**:

```java
// This is an excerpt from `CodexTerminalFactory.java`

Entity terminal = new Entity();
...
if (codexEntry != null) {
    terminal.addComponent(new CodexTerminalComponent(codexEntry));
    ...
}
...
```