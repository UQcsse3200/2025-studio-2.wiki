# Overview
The player needs a method to directly interact with some components of the world. The keyboard button 'E' has been mapped to a universal interact function that aims to allow the player to push buttons, activate levers, pickup upgrades, initiate NPC dialogue, etc.

## Implementation
So far the interact key is coded to play a small chime sound effect to let the user know an interact attempt has been made.

```
void interact() {
    // do something
    Sound interactSound = ServiceLocator.getResourceService().getAsset(
            "sounds/chimesound.mp3", Sound.class);
    interactSound.play();
  }
```

This method is located under components/player/PlayerActions.java