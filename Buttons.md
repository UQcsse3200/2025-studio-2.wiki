# Overview
The button is an entity that the player can physically interact with by colliding into it and pressing 'E' to 'push down' the button and likewise collide and press 'E' again to 'un-press' it. It is used in the puzzles to control other entities such as lifting and lowering platforms, spawning player upgrades and revealing keys.

Each button has:
- Visual texture based on its type (red for door, blue for platform, and white for timed)
- Pushed/not pushed state
- Collision detection for detecting the player colliding
- Listener for key press interact event 'E'
- A buttonToggled event that is triggered when the state is changed
- Rotation variable ("left", "right", "up", "down") for direction of placement
- ButtonComponentManager manager variable (for timed buttons only) to include them in a timed button puzzle

ButtonComponent contains the logic for the buttons and the button is created with ButtonFactory. ObjectContactListener detects collision between the player and a button and sets the player in range (via setPlayerInRangeOfButton), and then listens for a key press while the player is currently collided. ButtonManagerComponent manages the timed buttons and allows buttons to be added to the same ButtonComponentManager manager so they become part of the same timed puzzle (see [Timed Puzzle Buttons](https://github.com/UQcsse3200/2025-studio-2/wiki/Timed-Puzzle-Buttons) for more information).

## Design
The textures are pixel art pngs of a button and a pushed button. The art was created in pixel art and slightly darker colours to be aligned with the agreed design style of the overall game.

**Timed Buttons (originally standard buttons)**

<img width="100" height="125" alt="button" src="https://github.com/user-attachments/assets/16888ac0-b7e0-4a84-b9a1-4dfa2e189f23" />
<img width="100" height="125" alt="button_pushed" src="https://github.com/user-attachments/assets/e97e69fe-93d9-4244-a79c-34d781777f6d" />

**Door Buttons**

<img width="100" height="125" alt="red_button" src="https://github.com/user-attachments/assets/d1831ef3-a3a5-4166-8c9b-264cacc5abf5" />
<img width="100" height="125" alt="red_button_pushed" src="https://github.com/user-attachments/assets/23c2b020-aa3f-4c8f-9467-43adfb13172d" />

**Platform Buttons**

<img width="100" height="125" alt="blue_button" src="https://github.com/user-attachments/assets/6887a0f7-a65a-4020-86dc-b70bc5589bd7" />
<img width="100" height="125" alt="blue_button_pushed" src="https://github.com/user-attachments/assets/9246cc49-5047-4bb3-a864-a31db91fb862" />

Initially buttons were going to be created as two frame animations, but after testing the implementations it was found that simply changing the texture was easier as it could be toggled within the ButtonComponent class, so they are instead individual images created as their own entities.

Buttons have a rotation variable in their creation (if none specified, it will be left facing) that changes the rotation of the entity so that it can be placed on either sides of walls, and on the roof and floor. The push logic is also adjusted so they can only be pressed from the button side.

## Expected Behaviour
Players will encounter buttons throughout the level that are connected to other puzzle components (platforms, player upgrades and keys). When the player collides with the button from the direction of the press part and presses the button 'E' the button gets visually pushed in. 
- For red buttons a key will be spawned that can open a door that lets the player progress further in the puzzle or to the next puzzle
- For blue buttons a platform will move helping the player to progress further in the puzzle. The button can be un-pressed to return the platform to it's original position.
- For white buttons in groups, they all need to be pressed in order to spawn a player upgrade. These buttons are timed and un-press after a certain amount of time (15 seconds), so the player must reach all buttons before time runs out to complete the puzzle and spawn the player upgrade that helps them complete later puzzles. See [Timed Puzzle Buttons](https://github.com/UQcsse3200/2025-studio-2/wiki/Timed-Puzzle-Buttons)
### Video


https://github.com/user-attachments/assets/50525b78-666e-40f5-8f30-a165e9143cc5


## Example Usages
### Spawn a button
To spawn a button in a level:
```java
Entity button = ButtonFactory.createButton(false, "platform", "right");
spawnEntityAt(button, new GridPoint2(25,15), true,  true);
```
- createButton(false indicates to initially not be pushed, true if you want it to be created pushed. "platform" indicates the type to be a platform controlling button. Can be "door", "platform" or "timed" (timed will be chosen if you write anything else), "right" indicates the direction for the button to face (left will be chosen if you write anything other than left, right, down or up). 
- Note that door and platform buttons have no difference other than the colours to help the player understand what each does. Timed buttons automatically un-press after 15 seconds (even though not connected to a manager here).

### Listening for Button Events
**Option 1**

To implement the button so you can use its press to trigger other events:
- add an event listener in the desired class to change (i.e. in moving platforms) as follows:
```java
entity.getEvents().addListener("MovePlatform", this::onStart);
entity.getEvents().addListener("StopPlatform", this::onStop);
```
where onStart and onStop are methods.

- Then implement the listener as follows:
```java
button.getEvents().addListener("buttonToggled", (Boolean isPressed) -> {
    if (isPressed) {
        entity.getEvents().trigger("MovePlatform");
    } else {
        entity.getEvents().trigger("StopPlatform");
    }
});
```
where entity is the desired entity to change (i.e. platform).

**Option 2**

Alternatively in the game area you can write a method with what you would like to be implemented, and call this when the button is pushed (as I have done to spawn keys in the following code). This way you don't need an event listener in another class.
```java
button2.getEvents().addListener("buttonToggled", (Boolean isPushed) -> {
      if (isPushed && !keySpawned) {
        spawnKey();
        keySpawned = true;
      }
    });
```

To see how to implement timed buttons in puzzles see [Timed Puzzle Buttons](https://github.com/UQcsse3200/2025-studio-2/wiki/Timed-Puzzle-Buttons)
## Class UML Diagram (updated)

<img width="1321" height="650" alt="sprint 2 UML" src="https://github.com/user-attachments/assets/95bb85bd-e09c-4567-9329-f4e1909ac4c8" />


## Sequence Diagram
```mermaid
sequenceDiagram
    participant GameArea
    participant ButtonFactory
    participant TextureRenderComponent
    participant PhysicsComponent
    participant ColliderComponent
    participant ButtonComponent
    participant Player

    GameArea->>+ButtonFactory: createButton(isPressed=false, type="nothing", direction="right")

    ButtonFactory->>+TextureRenderComponent: addComponent(TextureRender)

    ButtonFactory->>+PhysicsComponent: addComponent(Physics)

    ButtonFactory->>+ColliderComponent: addComponent(Collider)

    ButtonFactory->>+ButtonComponent: addComponent(ButtonComponent)

    ButtonFactory-->>-GameArea: returns ButtonEntity
    GameArea->>GameArea: spawnEntityAt(ButtonEntity, position)

    Player->>ButtonComponent: collide()
    ButtonComponent->>ButtonComponent: setPlayerInRange(ColliderComponent)

    Player->>ButtonComponent: interact()
    ButtonComponent->>ButtonComponent: toggleButton()
    ButtonComponent->>GameArea: trigger("buttonToggled", true/false)
```