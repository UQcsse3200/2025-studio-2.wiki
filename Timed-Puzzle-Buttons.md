# Overview
Timed buttons are a special type of button used in puzzles that add a complete puzzle to the game. They require the player to press down all the buttons that are a part of the puzzle in 15 seconds to complete the puzzle and spawn a player upgrade, otherwise they are all un-pressed simultaneously after the 15 seconds runs out. The time left on the puzzle can be seen through a timer sign animation that plays after the first button is pressed, and displays above whichever button is pressed first in the puzzle. The timed puzzle buttons are managed by a ButtonManagerComponent which tracks their state and puzzle completion or failure, as well as spawning the timer entity through the TimerSignFactory.

Each timed button:
- Uses the white button texture so its easier for the player to understand what they must do
- Automatically unpresses after 15 seconds if puzzle not completed
- Belongs to a ButtonManagerComponent that manages button puzzle group logic and triggering events on completion/failure
- Has all regular button attributes and events
- Sign Entity displayed above if it is the first button in the puzzle pressed

These timed buttons increase the gameplay by adding an extra puzzle and trigger the spawning of player upgrades that also further the player through the game.

## Design
**Timed Buttons**

The textures are the same as regular timed buttons, to indicate that they are buttons that un-press automatically
The textures are pixel art pngs of a button and a pushed button. The art was created in pixel art and slightly darker colours to be aligned with the agreed design style of the overall game.

<img width="100" height="125" alt="button" src="https://github.com/user-attachments/assets/16888ac0-b7e0-4a84-b9a1-4dfa2e189f23" />
<img width="100" height="125" alt="button_pushed" src="https://github.com/user-attachments/assets/e97e69fe-93d9-4244-a79c-34d781777f6d" />


Like all other buttons they have a rotation variable in their creation (if none specified, it will be left facing) that changes the rotation of the entity so that it can be placed on either sides of walls, and on the roof and floor.

**Timer Sign**

The animation was created in pixel art and made to be brighter so it contrasts the dark background and can definitely be seen by the player. The bar animation indicates the time left as determined by the ButtonManagerComponent.

<img src="https://github.com/user-attachments/assets/6c46742a-7871-4b95-8950-06d993a41f95" alt="sign_timer" width="250" height="280">

## Expected Behaviour
Players will encounter groups of white buttons that they can tell are part of the timed button puzzle through the tooltip text displaying this information (including the time they have and the amount they must press). When the player collides with the button from the direction of the press part and presses the button 'E' the button gets visually pushed in. 
- Pressing one of the buttons starts the countdown and the timer sign displays, and beings going down
- All buttons must be found and pressed before the timer expires
- If successful (i.e. all pressed), a player upgrade is spawned and timer sign stops moving
- If unsuccessful, the player must try again. The buttons pushed in are reset to un-pressed and the timer stops, the timer sign disappearing
- Pressing any of the buttons again restarts the puzzle and it can be retried

### Video

https://github.com/user-attachments/assets/bcc0a124-c650-4695-9e59-2952d4ad0ca0


## Example Usages
### Spawn buttons and add to a manager
To create manager:
```java
Entity puzzleEntity = new Entity();
ButtonManagerComponent manager = new ButtonManagerComponent();
puzzleEntity.addComponent(manager);
ServiceLocator.getEntityService().register(puzzleEntity);
```
To then spawn buttons and add to manager:
```java
Entity button = ButtonFactory.createPuzzleButton(false, "timed", "right", manager);
button.addComponent(new TooltipSystem.TooltipComponent("Puzzle Button\nYou have 15 seconds to press all four", TooltipSystem.TooltipStyle.DEFAULT));
spawnEntityAt(button, new GridPoint2(53,6), true,  true);

Entity button2 = ButtonFactory.createPuzzleButton(false, "timed", "left", manager);
spawnEntityAt(button2, new GridPoint2(73,10), true,  true);

Entity button3 = ButtonFactory.createPuzzleButton(false, "timed", "right", manager);
spawnEntityAt(button3, new GridPoint2(53,13), true,  true);
```
the parameter of createPuzzleButton
- false indicates to initially not be pushed, true if you want it to be created pushed
- "timed" indicates the type to be a timed button
- "right" indicates the direction for the button to face (left will be chosen if you write anything other than left, right, down or up) 
- manager is the previously created ButtonManagerComponent (adding them all to the same manager means they are connected to one puzzle together)

### Listening for Timed Button Events
These are implemented the same as regular button events, but using the listener for "puzzleCompleted":

**Option 1**

To implement the button so you can use its completion to trigger other events:
- add an event listener in the desired class to change (i.e. in moving platforms) as follows:
```java
entity.getEvents().addListener("MovePlatform", this::onStart);
```
where onStart is a method.

- Then implement the listener as follows:
```java
puzzleEntity.getEvents().addListener("puzzleCompleted", () -> {
        entity.getEvents().trigger("MovePlatform");
});
```
where entity is the desired entity to change (i.e. platform).

**Option 2**

Alternatively in the game area you can write a method with what you would like to be implemented, and call this when the puzzle is completed (as I have done to spawn player upgrade in the following code). This way you don't need an event listener in another class.
```java
 puzzleEntity.getEvents().addListener("puzzleCompleted", () -> {
            Entity dashUpgrade = CollectableFactory.createGrappleUpgrade();
            spawnEntityAt(dashUpgrade, new GridPoint2(91,6), true,  true);
        });
```
## Class UML Diagram
Timed button UML diagram is included in UML diagram in [Buttons](../Buttons) that now has ButtonManagerComponent included.
## Sequence Diagram
```mermaid
sequenceDiagram
    participant GameArea
    participant Factory as ButtonFactory
    participant Manager as ButtonManagerComponent
    participant Button as ButtonComponent
    participant Player as PlayerEntity
    participant UpgradeFactory as CollectableFactory
    participant Texture as TextureRenderComponent
    participant Physics as PhysicsComponent
    participant Collider as ColliderComponent
    participant TimerFactory as TimerSignFactory

    GameArea->>+Manager: new ButtonManagerComponent()
    GameArea->>+Factory: createPuzzleButton(isPressed=false, type="nothing", direction="right", ButtonComponentManager=manager)
    
    Factory->>Texture: addComponent(TextureRender)
    Factory->>Physics: addComponent(Physics)
    Factory->>Collider: addComponent(Collider)
    Factory->>Button: addComponent(ButtonComponent)
    
    Button->>Manager: setPuzzleManager(Manager)
    Manager->>Manager: addButton(Button)

    Factory-->>-GameArea: returns Button Entity

    Player->>Button: interact 'E'

    alt Player in range and facing correct direction
        Button->>Button: toggleButton()
        alt Button pressed
            Button->>Button: trigger "buttonToggled" true
            Button->>Manager: onButtonPressed()
            Manager->>TimerFactory: createTimer(PUZZLE_TIME_LIMIT, buttonPos)
            TimerFactory-->>Manager: return TimerSign
        else Button unpressed
            Button->>Button: trigger "buttonToggled" false
        end
    end

    loop while puzzleActive
        Manager->>Manager: reduce puzzleTimer
        alt puzzleTimer > 0 and button pressed
            Manager->>Manager: checkAllButtonsPressed()
        else puzzleTimer <= 0
            Manager->>Button: forceUnpress()
        end
    end

    alt all buttons pressed within time
        Manager->>GameArea: trigger "puzzleCompleted"
        GameArea->>UpgradeFactory: createGrappleUpgrade()
        UpgradeFactory-->>GameArea: GrappleUpgrade Entity
        GameArea->>GameArea: spawnEntityAt(upgrade, position)
    end
```