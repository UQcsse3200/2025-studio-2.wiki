# Introduction
When writing an `InputComponent`, you may be tempted to check specific key codes in order to perform certain actions. However, in order to support user's being able to rebind keys to different actions, you should ideally be using the `Keymap` utility class. This stores a hash map of all actions (keys) to their corresponding key codes (values). It also provides several helpful methods for operating on the hash map.

# Usage
Methods and members in `Keymap` are static. You do not (and should not) instantiate the class.

## Defining mappings

### General

Mappings can be defined anywhere in the program by calling `Keymap.registerAction()`. Ideally, you should do this inside of `Keymap.setKeyMapDefaults()`. `Keymap.registerAction()` requires two parameters, the name of the action (`String`) and the key code for the action (`int`).

### Example
This is an example from `Keymap`:
``` Java
public static void setKeyMapDefaults() {
  // Player keybindings
  registerAction("PlayerUp", Input.Keys.W);
  registerAction("PlayerDown", Input.Keys.S);
  registerAction("PlayerLeft", Input.Keys.A);
  registerAction("PlayerRight", Input.Keys.D);
  registerAction("PlayerAttack", Input.Keys.SPACE);
  registerAction("PlayerInteract", Input.Keys.E);

  // Debug Terminal keybindings
  registerAction("TerminalModifier", Input.Keys.CONTROL_LEFT);
  registerAction("TerminalModifierAlt", Input.Keys.CONTROL_RIGHT);
  registerAction("TerminalToggle", Input.Keys.GRAVE);
}
```

## Getting key code

### General

Rather than checking for explicit key codes inside of an `InputComponent`, instead use `Keymap.getActionKeyCode()`. Specify the action as the parameter and the corresponding key code will be fetched from the map.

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
