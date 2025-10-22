# Overview

Both saving and loading is done via the usage of `SaveConfig` files and the provided `FileLoader` class. `GdxGame` has two methods for this:

- `public static void saveLevel(MainGameScreen.Areas area, Entity player, String path, FileLoader.Location location)`
- `public static SaveConfig loadSave(String path, FileLoader.Location location)`

`saveLevel()` creates a new `SaveConfig`, getting the inventory/upgrades from the Player entity, and getting the area passed to it as a parameter, then writing it to a `.json` file through the `FileLoader`.
`loadSave()` attempts to load an existing `.json` file representing `SaveConfig`. If the file itself or some of its fields are invalid, default values are used instead, making sure to prevent any crashes.

Notably, both methods require a `FileLoader.Location location` argument. This is because different method calls may require configs stored in different places. By default, the save config is stored at `FileLoader.Location.EXTERNAL`, meaning that the save file's location is independent of the game's location. However, as this is not the case for the configs used for JUnit testing, which are stored in the game's directory, we want to be able to specify that `FileLoader.Location.LOCAL` (or other possible locations) should be used.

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
String savePath = "configs" + File.separator + "save.json";

// Creates a new SaveConfig with an empty inventory and area=LEVEL_TWO, then saves it to specified path
GdxGame.saveLevel(area, player, savePath, FileLoader.Location.EXTERNAL);
```

### Loading:
```
String savePath = "configs" + File.separator + "save.json";

// Always returns a valid SaveConfig, even if the file itself was invalid
SaveConfig save = FileLoader.readClass(SaveConfig.class, savePath, FileLoader.Location.EXTERNAL);
```