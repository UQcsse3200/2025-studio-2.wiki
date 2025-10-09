# Moving Traps Puzzle Overview
The **Moving Traps Puzzle** is a puzzle area encountered by the player in level 2 game area of the game.

It is located on the middle level of the level 2 map (location shown circled in red below) and is reached after the bottom area has been traversed and then platforms climbed to the second area.

The puzzle involves four static platforms with moving traps moving up and down (into each other) between them. The floor is also lined with traps so the player cannot just walk underneath the puzzle, and so they have to make the jumps onto the platforms successfully. The player has to time their jumps between the moving traps and onto the next platform, and if they hit one of the moving traps or the floor traps they respawn at the start of the moving trap puzzle and lose 20 health (consistent with normal trap damage).

The player must go through and complete this puzzle area to progress further in the level and be able to reach the key and the door that takes them to the next level.

The moving traps are created by attaching a trap to a moving platform, in the LevelTwoGameArea, through the PositionSyncComponent.

_Currently waiting for the PositionSyncComponent to be pushed to main by the person who wrote it, then the moving traps will appear. Video displays area working in personal branch_
## Video of Area
https://github.com/user-attachments/assets/1eb5f87b-970a-498b-a778-8d6b906a7bc8

## Level 2 showing where the puzzle is located
<img width="1013" height="610" alt="image" src="https://github.com/user-attachments/assets/5feb8754-7abc-4418-adc8-aa3fd591dba0" />

## Implementation in Level 2
```java
//platform below
Vector2 offsetWorld = new Vector2(0f, 3f);
float platformSpeed = 4f;
GridPoint2 platformGridPos = new GridPoint2(i, 26);

Entity movingPlatform = PlatformFactory.createMovingPlatform(offsetWorld, platformSpeed);
movingPlatform.setScale(1f, 0.5f);
spawnEntityAt(movingPlatform, platformGridPos, true, true);

//trap below
Vector2 safeSpotStart = new Vector2(23, 17);

Entity spikesTrap = TrapFactory.createSpikes(safeSpotStart, 0f);
GridPoint2 trapGridPos = new GridPoint2(platformGridPos.x, platformGridPos.y + 1);

spikesTrap.addComponent(new PositionSyncComponent(movingPlatform));
spawnEntityAt(spikesTrap, trapGridPos, true, true);
```
The above code spawns the lower platform and attaches the trap to it. The same can then be done for the upper platform and trap just at a higher y co-ordinate, completing one full moving trap.