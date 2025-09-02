# Introduction
When writing an `InputComponent`, you may be tempted to check specific key codes in order to perform certain actions. However, in order to support user's being able to rebind keys to different actions, you should ideally be using the `Keymap` utility class. This stores a linked hash map of all actions (keys) to their corresponding key codes and a flag determining if they will be displayed in the settings menu (values). It also provides several helpful methods for operating on the linked hash map.

# Usage
Methods and members in `Keymap` are static. You do not (and should not) instantiate the class.

## Defining mappings

### General

Mappings can be defined anywhere in the program by calling `Keymap.registerAction()`. Ideally, you should do this inside of `Keymap.setKeyMapDefaults()`. `Keymap.registerAction()` requires three parameters: The name of the action (`String`), the key code for the action (`int`), and a true/false value for if the keybind will be shown in the settings menu (`boolean`).

If there is ever an error setting the action, the method returns `false`.

### Example
This is an example from `Keymap`:
``` Java
public static void setKeyMapDefaults() {
  // Player keybindings
  registerAction("PlayerUp", Input.Keys.W, true);
  registerAction("PlayerDown", Input.Keys.S, true);
  registerAction("PlayerLeft", Input.Keys.A, true);
  registerAction("PlayerRight", Input.Keys.D, true);
  registerAction("PlayerAttack", Input.Keys.SPACE, true);
  registerAction("PlayerInteract", Input.Keys.E, true);

  // Debug Terminal keybindings
  registerAction("TerminalModifier", Input.Keys.CONTROL_LEFT, false);
  registerAction("TerminalModifierAlt", Input.Keys.CONTROL_RIGHT, false);
  registerAction("TerminalToggle", Input.Keys.GRAVE, false);
}
```

## Updating mappings

### General

User's will be able to change their keybindings via the settings menu. For this reason, the class exposes a method for updating the key codes tied to an existing action named `Keymap.setActionKeyCode()`. Specify the action being updated as the parameter (`String`), as well as the new key code (`int`) and key map will update. This does not change the display flag whatsoever.

Be aware multiple actions cannot share the same key. If there is ever error updating an action the method returns `false`.

``` Java
// Presume the keymap already contains an action named "PlayerWalk", 
// which is bound to `Input.Keys.W`

if (Keymap.setActionKeyCode("PlayerWalk", Input.Keys.UP)) {
 // Code that runs if map was updated successfully
} else {
 // Handling for bad key code/action
}
```

## Getting key codes

### General

Rather than checking for explicit key codes inside of an `InputComponent`, instead use `Keymap.getActionKeyCode()`. Specify the action as the parameter and the corresponding key code will be fetched from the map. This will work for any action, even if it's display flag is `false`.

### Example

This example is from `KeyboardPlayerInputComponent`. Be aware that a `switch` statement would not work here since the key code cannot be evaluated at compile-time.
``` Java
public boolean keyDown(int keycode) {
  if (keycode == Keymap.getActionKeyCode("PlayerUp")) {
    walkDirection.add(Vector2Utils.UP);
    triggerWalkEvent();
    return true;
  } else if (keycode == Keymap.getActionKeyCode("PlayerLeft")) {
    walkDirection.add(Vector2Utils.LEFT);
    triggerWalkEvent();
    return true;
  } else if (keycode == Keymap.getActionKeyCode("PlayerDown")) {
    walkDirection.add(Vector2Utils.DOWN);
    triggerWalkEvent();
    return true;
  } else if (keycode == Keymap.getActionKeyCode("PlayerRight")) {
    walkDirection.add(Vector2Utils.RIGHT);
    triggerWalkEvent();
    return true;
  } else if (keycode == Keymap.getActionKeyCode("PlayerAttack")) {
    entity.getEvents().trigger("attack");
    return true;
  } else if (keycode == Keymap.getActionKeyCode("PlayerInteract")) {
    entity.getEvents().trigger("interact");
    return true;
  }

  return false;
}
```

## Using the linked hash map

It might prove useful to get the map containing all keybindings if you are creating an interface where you intend to show displayable actions and their corresponding key binds. `Keymap.getKeyMap()` returns a linked hash map where action names are mapped to the key code they are associated with. This differs from the internal key map used by the class, as it filters out any actions that are flagged as not displayable, and gets rid of the redundant flag altogether.

When iterating through this hash map, you can assume that entries returned are in the order they have been registered. That is, the first entry will be the first registered action, etc. 
