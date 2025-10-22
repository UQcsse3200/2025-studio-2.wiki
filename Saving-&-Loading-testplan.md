# Saving & Loading testplan

As all saving and loading is done through the provided `FileLoader` class that already has written tests to ensure correct functionality, tests for saving and loading additionally check that incorrect values are replaced with valid default values.

Configs used for tests are stored in /core/assets/test/files

## Saving

### Saving a config

Confirmed that by saving a valid save `testsave.json` via the static method `GdxGame.saveLevel()` and loading it back via the `FileLoader`, all fields are stored correctly.

## Loading

Tests use the static method `GdxGame.loadSave()`.

### Loading a valid config

Confirmed that if a valid config `validloadtest.json` is loaded via `GdxGame.loadSave()`, all values are retained without being overwritten by defaults.

### Loading a config with invalid area

Confirmed that if a partially valid config `invalidarealoadtest.json` with an area value that does not exist in the `MainGameScreen.Areas` enum, the area is overwritten by the default value of `LEVEL_ONE`. The resulting config is considered valid, and will load the game into the first level with the specified inventory and upgrades.

### Loading a config with null inventory/upgrades

Confirmed that if a partially valid config `noinventoryloadtest.json` with `null` instead of both the inventory and upgrade fields is loaded, new `HashMap<>` objects are created and assigned to the relevant fields. The resulting config is considered valid, and will load the game into the specified level with an empty inventory and no upgrades.

### Loading an empty file

Confirmed that if an empty file `empty.json` is loaded, both the area and the inventory/upgrades checks kicks in, causing a valid save config with area of `LEVEL_ONE` as well as empty hash maps for both the inventory and upgrades to be created and returned. The resulting config is considered valid, and will load the game into the specified level with an empty inventory and no upgrades.

### Loading a non-existent file

Confirmed that if a non-existent file is loaded, both the area and the inventory/upgrades checks kicks in, causing a valid save config with area of `LEVEL_ONE` as well as empty hash maps for both the inventory and upgrades to be created and returned. The resulting config is considered valid, and will load the game into the specified level with an empty inventory and no upgrades.
