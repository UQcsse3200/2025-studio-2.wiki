# Overview
The button is an entity that the player can physically interact with by colliding into it and pressing 'E' to 'push down' the button and likewise collide and press 'E' again to 'un-press' it. It is used in the puzzles to control other entities such as opening and closing doors, lifting and lowering platforms, and revealing keys.

Each button has:
- Visual texture based on its type (red for door, blue for platform, and white for standard)
- Pushed/not pushed state
- Collision detection for detecting the player colliding on push
- Listener for key press interact event 'E'
- A buttonToggled event that is triggered when the state is changed

ButtonComponent contains the logic for the buttons and the button is created with ButtonFactory. ButtonColliderComponent detects collision between the player and a button and listens for a key press.

## Design
The initial textures are basic pixel art pngs of a button and a pushed button. Future implementation will include higher quality art that fits with the game style, the initial ones are simply for testing.

**Standard Buttons**

<img width="232" height="295" alt="white_button" src="https://github.com/user-attachments/assets/40268cc0-0704-4821-80d1-d1f29c42444e" />
<img width="189" height="297" alt="white_button_pushed" src="https://github.com/user-attachments/assets/5a4e9d5e-90c4-4287-83f8-a169c891ef00" />

**Door Buttons**

<img width="198" height="260" alt="red_button" src="https://github.com/user-attachments/assets/0b28ad96-2f83-439f-aeec-71c2a6424d17" />
<img width="197" height="260" alt="red_button_pushed" src="https://github.com/user-attachments/assets/ec32f7ab-3d18-43eb-8a2e-e8bc42c593e9" />

**Platform Buttons**

<img width="196" height="260" alt="blue_button" src="https://github.com/user-attachments/assets/4c5a3eec-28b8-499d-9a19-b3260d081570" />
<img width="196" height="259" alt="blue_button_pushed" src="https://github.com/user-attachments/assets/fe23eaa2-7b83-4e19-8a48-8f9580fc3780" />

Initially buttons were going to be created as two frame animations, but after testing the implementations it was found that simply changing the texture was easier as it could be toggled within the ButtonComponent class, so they are instead individual images created as their own entities.

_- (TO IMPLEMENT): changing orientation easily do can be placed on different walls (will have to change collision direction logic)_

## Expected Behaviour
Players will encounter buttons throughout the level that are connected to other puzzle components (doors, platforms and keys). When the player collides with the button from the direction of the press part and presses the button 'E' the button gets visually pushed in. 
- For red buttons a door will be opened that lets the player progress further in the puzzle or to the next puzzle
- For blue buttons a platform will move helping the player to progress further in the puzzle
- For white buttons they will all need to be pressed in order to reveal a key. These buttons are timed _(TO IMPLEMENT)_ and will un-press after a certain amount of time, so the player must reach all buttons before time runs out to complete the puzzle and progress

_(TODO): video of working?_

## Example Usages
### Spawn a button
To spawn a button in a level:
```java
Entity button = ButtonFactory.createButton(false, "platform");
spawnEntityAt(button, new GridPoint2(25,15), true,  true);
```
- createButton(false indicates to initially not be pushed, true if you want it to be created pushed. "platform" indicates the type to be a platform controlling button. Can be "door", "platform" or "standard" (standard will be chosen if you write anything else))

### Listening for Button Events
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

## UML Diagram
_- (TODO): class diagram_



