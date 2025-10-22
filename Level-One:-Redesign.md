
## Redesign Goals

As the first level of the game, Level One: The Depths introduces players to core mechanics and puzzle components for the first time.  To accommodate the addition of two new game levels and tutorial cutscenes, it was redesigned to incorporate a tutorial experience at the start of the player's journey. 

Early playtests during the first two sprints showed that players could quickly traverse the level, triggering the key and reaching the exit while bypassing side areas and interactive objects. To encourage exploration and ensure players engagement with all content, the level layout was adjusted through smaller, targeted changes.  These adjustments preserved the original look and design of the level, moderated player movement to the appropriate difficulty, and prevented skipping content - while still allowing speedrunners to enjoy the level. 

## Redesign Plan
<img width="1629" height="991" alt="image" src="https://github.com/user-attachments/assets/1e035339-1c79-48bd-8c54-eeb0e3090b50" />  
Brightness and contrast altered in image to increase object visibility

## Object Positioning
Minor changes were made to the position of objects in Level One to encourage exploration of the side areas and interaction with the puzzles in the game. 

The duplicate dash spawn was removed, and the single **dash** upgrade is now located under the set of non-moving platforms near the player's starting area. This provides the player with short bursts of speed when moving horizontally by using the Left-Shift key.

The **door key** no longer spawns near the door.  Instead the player is required to navigate through the bat room on the left side of the screen to reach the key, after pressing the red button on the right side.

The player upgrades **glide** and **jetpack** were removed from Level One. 

## Further Object Changes (Sprint 4)
Existing objects were moved and new objects were introducted in Level 4 to polish the appearance and playability of Level One, as follows: 
- The **Jump Tutorial** image was placed in the pit, which is the first object the player should single-jump over).
- The **Codex Terminal** was moved to the left of the player's spawn position.
- The **Box-activated Pressure Plate** near the start of Level One was repositioned on **new Platforms** in the top right corner of Level One. 
- The **pressurePlatePlatform** near the start of Level One was repositioned in the top right corner, and a second pressurePlatePlatform was also created.  Both of these pressurePlatePlatforms are activated by the repositioned box-activated Pressure Plate. 
- A **new weighted box** was spawned to activate the pressure plate in the top right corner.
- A **new platform** was positioned on the right side of the vertical column near the player's spawn position to allow the player to return to the starting position if they forget to pick up the box or dash upgrade. 
- Initially a **new Platform** was spawned underneath the doorway, and the **Computer Terminal** is now situated on this new terminal.  This has now been removed as the Computer Terminal will feature in the Boss Level.

These changes were made prior to being incorporated into the new Game Area config files and spawner system.

## Character movement
The character has access to a lot of movement abilities at the start of the game. Some of these increase the player's horizontal or vertical jump distance.<br>

To allow the player to keep access to some of its movement abilities whilst preventing the player from skipping over critical parts of the content, the **ladders** in Level One were redesigned (see below) so that only the top parts of them initially spawn, requiring the player to interact with other areas of the map before each ladder can be traversed.  This also encourages the player to learn how to use the weighted box platform.  The player's jump distance was taken into account when deciding the initial starting height of the ladders.<br>

The **glide** and **jetpack** player upgrades were removed from Level One to prevent the player accessing higher-level upgrades that allow them to increase the horizontal and vertical movement distance.

## Keyboard Player Input Component

The `KeyboardPlayerInputComponent` was also updated to register all new ladders in the game after each extension had spawned, and only allow the player to climb a ladder extension after it had extended, and not when it had retracted.  (This prevents the player from climbing in thin air to reach the upper part of the ladder.)

This required a minor changes to a couple of lines of code in the keyDown() and keyUp() methods, forcing this part of the code to call the `findLadders()` method, instead of changing the current `this.ladders` instance, before implementing the logic. 

The `KeyboardPlayerInputComponent.inFrontOfLadder()` private method was also re-written to calculate both the player and ladder's position by their centre pixel, not by their lower left corner, to better compare overlapping margins between the player and ladder segments.  This allowed the player's positioning against the ladder to be better controlled, removing a previous bug that had allowed the player to climb the ladder whilst standing outside the right handrail.  The code was also altered so that the player would recognise they were in front of ladder if they walked away from one but then returned.  

## Ladders
The existing code spawned two stationary ladders in Level One.  These ladders either reached the ground level or a platform, allowing the player to climb them and traverse the map vertically, avoiding any interaction with side objects.  

This code was updated to only spawn the upper part of a ladder at the start of a level or when a level resets. 
Pressure plates activated by the player's weight or that of a box were also added to the map, one for each ladder. 

When a weighted box is placed on the pressure plate, the bottom part of the nearby ladder appears, rung by rung in a downwards direction to mimic the extending of a fire escape ladder to the ground.  The player can also jump on the pressure plate to extend the ladder, but the ladder will retract when the player leaves the pressure plate.  This requires the player to place a weighted box on the pressure plate to climb the ladder.

The delay in displaying individual rungs was achieved by using `Timer.schedule()` to spawn each rung in a descending y position half a second after the previous rung. 

This forces the player to visit the outer right side of the map to press the ladder buttons before moving upwards. It also changes the static ladders into a moving object. 

`Gdx.app.postRunnable()` ensures safe removal of rungs on retraction, avoiding physics engine conflicts.

### Ladders Video

https://github.com/user-attachments/assets/4752b631-0ba1-4899-8cb6-4f23ede0e501

### UML Sequence Diagram
<img width="984" height="947" alt="Ladders Sequence Diagram" src="https://github.com/user-attachments/assets/e8cfc63c-e4fa-4cf4-b45c-699aa4af3664" />

### Code relating to one of the ladders in Level One
```java
    private final int lowerLadderX = 52;
    private final int lowerLadderY = 4;
    private final int lowerLadderHeight = 18;
    private final int lowerLadderOffset = 13;
    private boolean isLowerLadderExtended = false;
    private boolean isLowerLadderSpawning = false;
    private final List<Entity> lowerLadderBottomSegments = new ArrayList<>();

    private void spawnLadders() {
        isLowerLadderExtended = false;
        for(int i = lowerLadderOffset; i < lowerLadderHeight; i++) {
            GridPoint2 ladderPosition = new GridPoint2(lowerLadderX, (lowerLadderY + i));
            Entity ladder = LadderFactory.createStaticLadder();
            ladder.setScale(1f, 1f);
            spawnEntityAt(ladder, ladderPosition, false, false);
            }

    private void spawnLowerLadderPressurePlate() {
        int x = 73;
        int y = 4;
        GridPoint2 lowerLadderPressurePlatePosition = new GridPoint2(x, y);
        Entity lowerLadderPressurePlate = PressurePlateFactory.createBoxOnlyPlate();
        lowerLadderPressurePlate.addComponent(new TooltipSystem.TooltipComponent(
                "Push to release ladder",
                TooltipSystem.TooltipStyle.DEFAULT ));
        spawnEntityAt(lowerLadderPressurePlate, lowerLadderPressurePlatePosition, true, true);

        // Ladder extends and retracts when activating pressure plate
        lowerLadderPressurePlate.getEvents().addListener("platePressed", () -> {
            if (!isLowerLadderExtended && lowerLadderBottomSegments.isEmpty() && !isLowerLadderSpawning) {
                isLowerLadderExtended = true;
                isLowerLadderSpawning = true;

                Timer.schedule(new Timer.Task() {
                    int rung = lowerLadderOffset - 1;

                    @Override
                    public void run() {
                        if (rung < 0) {
                            this.cancel();
                            isLowerLadderSpawning = false;
                            return;
                        }
                        GridPoint2 lowerLadderPosition = new GridPoint2(lowerLadderX, lowerLadderY + rung);
                        Entity lowerLadderRung = LadderFactory.createStaticLadder();
                        lowerLadderRung.setScale(1f, 1f);
                        spawnEntityAt(lowerLadderRung, lowerLadderPosition, false, false);
                        lowerLadderBottomSegments.add(lowerLadderRung);
                        rung--;
                    }
                    // Initial delay, and delay between rungs (avoid partially spawned rungs)
                }, 0.05f, 0.05f);
            }
        });

        lowerLadderPressurePlate.getEvents().addListener("plateReleased", () -> {
            if (isLowerLadderExtended && !isLowerLadderSpawning) {
                isLowerLadderExtended = false;

                // Delays disposal of bottom ladder rungs until next frame to avoid physics engine lock
                Gdx.app.postRunnable(() -> {
                    for (Entity rung : lowerLadderBottomSegments) {
                        rung.dispose();
                        areaEntities.remove(rung);
                    }
                    isLowerLadderSpawning = false;
                    isLowerLadderExtended = false;
                    lowerLadderBottomSegments.clear();
                });
            }
        });
    }
```


