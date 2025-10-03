
## Redesign Goals

As the first level of the game, Level One: The Depths introduces players to core mechanics and puzzle components for the first time.  To accommodate the addition of two new game levels and tutorial cutscenes, it was redesigned to incorporate a tutorial experience at the start of the player's journey. 

Early playtests during the first two sprints showed that players could quickly traverse the level, triggering the key and reaching the exit while bypassing side areas and interactive objects. To encourage exploration and ensure players engagement with all content, the level layout was adjusted through smaller, targeted changes.  These adjustments preserved the original look and design of the level, moderated player movement to the appropriate difficulty, and prevented skipping content - while still allowing speedrunners to enjoy the level. 

## Redesign Plan
<img width="1629" height="991" alt="image" src="https://github.com/user-attachments/assets/1e035339-1c79-48bd-8c54-eeb0e3090b50" />  
Brightness and contrast altered in image to increase object visibility

## Character movement
The character has access to a lot of movement abilities at the start of the game. Some of these increase the player's horizontal or vertical jump distance.<br>

To allow the player to keep access to some of its movement abilities whilst preventing the player from skipping over critical parts of the content, the **ladders** in Level One were redesigned (see below) so that on the top parts of them initially spawn, requiring the player to interact with other areas of the map before each ladder can be traversed.  This also encourages the player to learn how to use the weighted box platform.  The player's jump distance was taken into account when deciding the initial starting height of the ladders.<br>

The **glide** and **jetpack** player upgrades were removed from Level One to prevent the player accessing these higher-level upgrades that allow them to increase the horizontal and vertical movement distance.

## Object Positioning
Minor changes were made to the position of objects in Level One to encourage exploration of the side areas and interaction with the puzzles in the game. 

The duplicate dash spawn was removed, and the single **dash** cube is now located under the set of non-moving platforms near the player's starting area. This provides the player with short bursts of speed when moving horizontally by using the Left-Shift key.

The **door key** no longer spawns near the door.  Instead the player is required to navigate through the bat room on the left side of the screen to reach the key, after pressing the red button on the right side.

And as mentioned above, the player upgrades **glide** and **jetpack** were removed from Level One.  

## Ladders
The existing code spawned two stationary ladders in Level one.  These ladders either reached the ground level or a platform, allowing the player to climb them and traverse the map vertically, avoiding any interaction with side objects.  

This code was updated to only spawn the upper part of a ladder at the start of a level or when a level resets. 
Buttons that activate the ladder extensions were also added to the map.

When an event occurs (independent to each ladder, such as a button press), the bottom part of a ladder then appears, rung by rung in a downwards direction to mimic the extending of a fire escape ladder to the ground.  This then allows the player to traverse up the ladder.  
The delay in displaying individual rungs was achieved by using the libGDX Timer methods to display each rung in a descending y position half a second after the previous rung. 

This forces the player to visit the outer right side of the map to press the ladder buttons before moving upwards. It also changes the static ladders into a moving object. 

```java
        // Upper Ladder dimensions
    private final int upperLadderX = 59;
    private final int upperLadderY = 36;
    private final int upperLadderHeight = 16;
    private final int upperLadderOffset = 11;
    private boolean isUpperLadderExtended = true;
    // Lower Ladder dimensions
    private final int lowerLadderX = 52;
    private final int lowerLadderY = 4;
    private final int lowerLadderHeight = 18;
    private final int lowerLadderOffset = 13;
    private boolean isLowerLadderExtended = true;

    private void spawnLadders() {
        // Upper ladder
        isUpperLadderExtended = false;
        for(int i = upperLadderOffset; i < upperLadderHeight; i++) {
            GridPoint2 ladderPos = new GridPoint2(upperLadderX, (upperLadderY + i));
            Entity ladder = LadderFactory.createStaticLadder();
            ladder.setScale(1f, 1f);
            spawnEntityAt(ladder, ladderPos, false, false);
        }
        // Lower ladder
        isLowerLadderExtended = false;
        for(int i = lowerLadderOffset; i < lowerLadderHeight; i++) {
            GridPoint2 ladderPosition = new GridPoint2(lowerLadderX, (lowerLadderY + i));
            Entity ladder = LadderFactory.createStaticLadder();
            ladder.setScale(1f, 1f);
            spawnEntityAt(ladder, ladderPosition, false, false);
        }
    }
    private void spawnUpperLadderButton() {
        int x = 63;
        int y = 37;
        GridPoint2 upperLadderButtonPosition = new GridPoint2(x, y);
        Entity upperLadderButton = ButtonFactory.createButton(false, "upperLadder", "left");
        upperLadderButton.addComponent(new TooltipSystem.TooltipComponent(
                "Push to release ladder",
                TooltipSystem.TooltipStyle.DEFAULT ));
        spawnEntityAt(upperLadderButton, upperLadderButtonPosition, true, true);

        // Ladder extends on first press (not reversible)
        upperLadderButton.getEvents().addListener("buttonToggled", (Boolean isPressed) -> {
            if (isPressed && !isUpperLadderExtended) {
                isUpperLadderExtended = true;
                for (int i = upperLadderOffset - 1; i >= 0; i--) {
                    final int rung = i;
                    Timer.schedule(new Timer.Task(){
                        @Override
                        public void run() {
                            GridPoint2 upperLadderPosition = new GridPoint2(upperLadderX, (upperLadderY + rung));
                            Entity upperLadder = LadderFactory.createStaticLadder();
                            upperLadder.setScale(1f, 1f);
                            spawnEntityAt(upperLadder, upperLadderPosition, false, false);
                        }
                    }, 0.05f * (upperLadderOffset - 1 - i));
                }
            }
        });
    }
    private void spawnLowerLadderButton() {
        int x = 74;
        int y = 5;
        GridPoint2 lowerLadderButtonPosition = new GridPoint2(x, y);
        Entity lowerLadderButton = ButtonFactory.createButton(false, "lowerLadder", "left");
        lowerLadderButton.addComponent(new TooltipSystem.TooltipComponent(
                "Push to release ladder",
                TooltipSystem.TooltipStyle.DEFAULT ));
        spawnEntityAt(lowerLadderButton, lowerLadderButtonPosition, true, true);

        // Ladder extends on first press (not reversible)
        lowerLadderButton.getEvents().addListener("buttonToggled", (Boolean isPressed) -> {
            if (isPressed && !isLowerLadderExtended) {
                isLowerLadderExtended = true;
                for (int i = lowerLadderOffset - 1; i >= 0; i--) {
                    final int rung = i;
                    Timer.schedule(new Timer.Task(){
                        @Override
                        public void run() {
                            GridPoint2 lowerLadderPosition = new GridPoint2(lowerLadderX, (lowerLadderY + rung));
                            Entity ladder = LadderFactory.createStaticLadder();
                            ladder.setScale(1f, 1f);
                            spawnEntityAt(ladder, lowerLadderPosition, false, false);
                        }
                    }, 0.05f * (lowerLadderOffset - 1 - i));
                }
            }
        });
    }
```

The `KeyboardPlayerInputComponent` was also updated to register all new ladders in the game after each extension had spawned, and only allow the player to climb a ladder extension after it had extended, and not while it was not visible.  (This prevents the player from climbing in thin air to reach the upper part of the ladder.)

This required a minor changes to a couple of lines of code in the keyDown() and keyUp() methods, forcing this part of the code to call the `findLadders()` method, instead of changing the current `this.ladders` instance, before implementing the logic. 

The `KeyboardPlayerInputComponent.inFrontOfLadder()` private method was also re-written to calculate both the player and ladder's position by their centre pixel, not by their lower left corner, to better compare overlapping margins between the player and ladder segments.  This allowed the player's positioning against the ladder to be better controlled, removing a previous bug that had allowed the player to climb the ladder whilst standing outside the right handrail.  The code was also altered so that the player would recognise they were in front of ladder if they walked away from one but then returned.  

