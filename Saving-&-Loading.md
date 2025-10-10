# Overview

Both saving and loading is done via the usage of `SaveConfig` files and the provided `FileLoader` class. `GdxGame` has two methods for this:

- `public static void saveLevel(MainGameScreen.Areas area, Entity player, String path)`
- `public static SaveConfig loadSave(String path)`

`saveLevel()` creates a new `SaveConfig`, getting the inventory/upgrades from the Player entity, and getting the area passed to it as a parameter, then writing it to a `.json` file through the `FileLoader`.
`loadSave()` attempts to load an existing `.json` file representing `SaveConfig`. If the file itself or some of its fields are invalid, default values are used instead, making sure to prevent any crashes.

## `SaveConfig` implementation

```
public class SaveConfig {
    public MainGameScreen.Areas area;
    public Map<String, Integer> inventory;
    public Map<String, Integer> upgrades;
}
```

## Example usage:

### Saving:
```
GdxGame game = new GdxGame();
InventoryComponent inv = new InventoryComponent();
Entity player = new Entity();
player.addComponent(inv);
MainGameScreen.Areas area = MainGameScreen.Areas.LEVEL_TWO;

// Creates a new SaveConfig with an empty inventory and area=LEVEL_TWO, then saves it to specified path
game.saveLevel(area, player, "configs/save.json");
```

### Loading:
```
// Always returns a valid SaveConfig, even if the file itself was invalid
SaveConfig save = FileLoader.readClass(SaveConfig.class, "configs/save.json");
```