# Overview
The player needs a method to directly interact with some components of the world. The keyboard button 'E' has been mapped to a universal interact function that aims to allow the player to push buttons, activate levers, pickup upgrades, initiate NPC dialogue, etc.

## Implementation
So far the interact key is coded to play a small chime sound effect to let the user know an interact attempt has been made. The sound effect has to first be loaded in an array of possible sounds:

`
private static final String[] forestSounds = {"sounds/Impact4.ogg", "sounds/chimesound.mp3"};
`

And then is retrieved like so:

```
void interact() {
    // do something
    Sound interactSound = ServiceLocator.getResourceService().getAsset(
            "sounds/chimesound.mp3", Sound.class);
    interactSound.play();
  }
```

This method is located under components/player/PlayerActions.java and will be the method to be updated when new features are added.

The key press is coded as such, where we are adding a new possible key stroke to a pre-existing set and then calling an event and triggering an action.
```
    case Keys.E:
        entity.getEvents().trigger("interact");
        return true;
```

## PlayerActions Class UML Diagram
<img width="943" height="873" alt="image" src="https://github.com/user-attachments/assets/ea13882f-410e-461a-8fe4-904c24242941" />
