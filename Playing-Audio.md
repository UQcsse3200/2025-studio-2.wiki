# Introduction

Audio, e.g. Sounds and music files, can be easily added into the game using libgdx [Sound](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Sound.html) and [Music](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/audio/Music.html). There is no single audio service, instead audio can be played when and where needed once loaded by the `ResourceService`.

# Usage

## Example: Sound Effect

1. **Load sound:** Ensure the sound file has been loaded in an active resource batch by the `Resource Service` using `loadSounds()`.
``` Java
private static final String[] soundsToLoad = {"sounds/sound.ogg"};
resourceService.loadSounds(soundsToLoad);
```
2. **Play sound:** Retrieve the sound from the `Resource Service` using `getAsset()`. Configure the playback settings, then use `play()` to play the file. Always specify `UserSettings.getMasterVolume()` as a parameter to `play()` so that the sound's volume is multiplied by [0, 1] depending on the user's set master volume.
``` Java
Sound sound = ServiceLocator.getResourceService().getAsset("sounds/sound.ogg", Sound.class);
sound.play(UserSettings.getMasterVolume());
```

## Example: Background Music

1. **Load music:** Ensure the music file has been loaded in an active resource batch by the `Resource Service` using `loadMusic()`.
``` Java
private static final String[] musicToLoad = {"sounds/music.mp3"};
resourceService.loadMusic(musicToLoad);
```
2. **Play music:** Retrieve the music from the `Resource Service` using `getAsset()`. Configure the playback settings, then use `play()` to play the music. Always set the music volume with `UserSettings.getMusicVolumeNormalized()` as a parameter to `setVolume()` so that the music's volume is multiplied by [0, 1] depending on the user's set master volume and music volume.

The following example is set to loop, and to play with volume at 30% with respect to the master volume and music volume in the user settings.
``` Java
Music music = ServiceLocator.getResourceService().getAsset("sounds/music.mp3", Music.class);
music.setLooping(true);
music.setVolume(0.3f * UserSettings.getMusicVolumeNormalized());
music.play();
```