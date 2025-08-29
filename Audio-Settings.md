# Introduction
User's have the ability to control the volume of audio in the game. User's, via the the settings screen, are able to set:
* Master volume (The global volume of the application)
* Music volume (The volume of background music)

# Usage

## Master Volume

### Description

The master volume is a float from [0, 1] that represents a volume percentage. In order to ensure consistent loudness across the application, all sounds played should have their volume multiplied by it.

### Getting

The master volume can be retrieved from `UserSettings` using the `getMasterVolume()` method.
### Example

The following example loads a sound and plays it at the master volume:

``` Java
private static final String[] soundsToLoad = {"sounds/sound.ogg"};
resourceService.loadSounds(soundsToLoad);

Sound sound = ServiceLocator.getResourceService().getAsset("sounds/sound.ogg", Sound.class);
sound.play(UserSettings.getMasterVolume());
```

## Music Volume

### Description

The music volume is a float from [0, 1] that represents a volume percentage. Music sounds should have their volume multiplied by the normalized music volume. The normalized music volume is simply the product of the master volume percentage and the music volume percentage (this way, the music volume is also effected by master volume).

### Getting

The music volume alone should never be retrieved. Instead retrieve `getMusicVolumeNormalized()` from `UserSettings`.

### Example

The following example loads music and plays it at the normalized music volume:

``` Java
private static final String[] musicToLoad = {"sounds/music.mp3"};
resourceService.loadMusic(musicToLoad);

Music music = ServiceLocator.getResourceService().getAsset("sounds/music.mp3", Music.class);
music.setLooping(true);
music.setVolume(0.3f * UserSettings.getMusicVolumeNormalized());
music.play();
```
