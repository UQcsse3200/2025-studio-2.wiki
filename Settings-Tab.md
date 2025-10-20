# Settings Tab

The Settings Tab is a component of the pause menu that allows players to adjust game settings during gameplay.

## Features

### Brightness Control
- **Brightness Slider**: Slider to control in-game brightness. This setting is saved between sessions

### Volume Controls

- **Master Volume**: Controls overall game volume
- **Music Volume**: Controls background music volume  

### Keybind Rebinding

- **Click to Rebind**: Click any keybind button to enter rebinding mode
- **Key Capture**: Press any key to assign it to the selected action
- **Visual Feedback**: Buttons show "Press Key" during rebinding

### Settings Management

- **Apply Button**: Saves all pending changes to user settings
- **Restore Defaults**: Resets all keybinds to their default values
- **Persistent Storage**: Settings are saved to the user's settings file

## Implementation

The `SettingsTab` class handles:

- UI layout and styling using Scene2D components
- Keybind rebinding logic with temporary storage
- Integration with the `Keymap` system for dynamic updates
- Settings persistence through `UserSettings`

## Usage

Players can access the Settings Tab through the pause menu during gameplay to:

1. Adjust audio levels using sliders
2. Rebind keys by clicking keybind buttons and pressing new keys
3. Apply changes or restore defaults as needed

The settings persist across game sessions and are automatically loaded on startup.

## See Also

- [UI](UI.md) - UI system overview.
- [Settings](Settings.md) - Settings overview.