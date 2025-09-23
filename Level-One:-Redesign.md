
## Redesign Goals

As the first level of the game, Level One: The Depths introduces players to core mechanics and puzzle components for the first time.  To accommodate the addition of two new game levels and tutorial cutscenes, it was redesigned to incorporate a tutorial experience at the start of the player's journey. 

Early playtests during the first two sprints showed that players could quickly traverse the level, triggering the key and reaching the exit while bypassing side areas and interactive objects. To encourage exploration and ensure players engagement with all content, the level layout was adjusted through smaller, targeted changes.  These adjustments preserved the original look and design of the level, moderated player movement to the appropriate difficulty, and prevented skipping content - while still allowing speedrunners to enjoy the level. 

## Redesign Plan
<img width="1629" height="991" alt="image" src="https://github.com/user-attachments/assets/1e035339-1c79-48bd-8c54-eeb0e3090b50" />  
Brightness and contrast altered in image to increase object visibility

## Character movement
[coming soon...]

## Ladders
[coming soon...]
Existing ladder code that spawns two stationary ladders in Level one
```java
    private void spawnLadder() {
        //builds ladder up 1 segment at a time to the specified height starting at the given x/y position
        int x = 52;
        int y = 4;
        int height = 18;
        for (int i = 0; i < height; i++) {
            GridPoint2 ladderPos = new GridPoint2(x, (y + i));
            Entity ladder = LadderFactory.createStaticLadder();
            ladder.setScale(1f, 1);
            spawnEntityAt(ladder, ladderPos, false, false);
        }

        GridPoint2 basePos = new GridPoint2(59, 35);
        Entity base = LadderFactory.createLadderBase();
        base.setScale(1f, 1);
        spawnEntityAt(base, basePos, false, false);

        x = 59;
        y = 36;
        height = 16;
        for (int i = 0; i < height; i++) {
            GridPoint2 ladderPos = new GridPoint2(x, (y + i));
            Entity ladder = LadderFactory.createStaticLadder();
            ladder.setScale(1f, 1);
            spawnEntityAt(ladder, ladderPos, false, false);
        }
    }
```

## Platforms
[coming soon...]

## Object Positioning
[coming soon...]
