The **Bat Cave** is a puzzle area encountered by the player in Level 1 The Depths.  

It is located in the upper-left corner of the Level 1 map (see plan below) and can be reached by a series of platforms and movement challenges.  

Several [bats](https://github.com/UQcsse3200/2025-studio-2.wiki.git) are flying around inside this cave.
If the player touches (collides) with a bat, they are knocked back and lose 5 health. 

The player may avoid entering this room, but there is a power-up reward (to be implemented) for those who dare to brave its dangers. <br>

### Video
https://github.com/user-attachments/assets/04029b3c-cfbe-4c4a-9688-4dfddab46eb8

### Level One Plan
__Plan provided by Levi (Team 1 Player) to design committee on 10 September.__
<img width="850" height="600" alt="Level 1 The Depths" src="https://github.com/user-attachments/assets/2192aa2e-426e-4b44-8d1c-9b3bb1a04be2" /><br>

## Spawn Flying Bats

The group of bats flying in this room is located in the spawnLevelOneBatRoom() method within the game area.
Flying bats are created by calling the autonomousBoxBuilder's build() method in BoxFactory. 
Each flying bat can be spawned at coordinates provided on creation, and a number of other attributes can be specified if default values are not sufficient.

```java
    private void spawnLevelOneBatRoom() {
        int offsetX = 0;
        int offsetY = 0;

        BoxFactory.AutonomousBoxBuilder batBuilder1 = new BoxFactory.AutonomousBoxBuilder();
        Entity lowHorizontalBat = batBuilder1
                .moveX(3f + offsetX, 10f + offsetX).moveY(36f + offsetY, 36f + offsetY)
                .texture("images/flying_bat.atlas")
                .speed(4f).build();
        spawnEntityAt(lowHorizontalBat, new GridPoint2(
                        (int) batBuilder1.getSpawnX() + offsetX,
                        (int) batBuilder1.getSpawnY() + offsetY),
                true, true);

        BoxFactory.AutonomousBoxBuilder batBuilder2 = new BoxFactory.AutonomousBoxBuilder();
        Entity highHorizontalBat1 = batBuilder2
                .moveX(1f + offsetX, 10f + offsetX).moveY(46f + offsetY, 46f + offsetY)
                .texture("images/flying_bat.atlas")
                .build();
        spawnEntityAt(highHorizontalBat1, new GridPoint2(
                        (int) batBuilder2.getSpawnX() + offsetX,
                        (int) batBuilder2.getSpawnY() + offsetY),
                true, true);

        BoxFactory.AutonomousBoxBuilder batBuilder3 = new BoxFactory.AutonomousBoxBuilder();
        Entity highHorizontalBat2 = batBuilder3
                .moveX(1f + offsetX, 10f + offsetX).moveY(53f + offsetY, 53f + offsetY)
                .texture("images/flying_bat.atlas")
                .speed(6f)
                .build();
        spawnEntityAt(highHorizontalBat2, new GridPoint2(
                        (int) batBuilder3.getSpawnX() + offsetX,
                        (int) batBuilder3.getSpawnY() + offsetY),
                true, true);

        BoxFactory.AutonomousBoxBuilder batBuilder4 = new BoxFactory.AutonomousBoxBuilder();
        Entity diagonalBat1 = batBuilder4
                .moveX(5f + offsetX, 10f + offsetX).moveY(19f + offsetY, 25f + offsetY)
                .texture("images/flying_bat.atlas")
                .speed(4f)
                .build();
        spawnEntityAt(diagonalBat1, new GridPoint2(
                        (int) batBuilder4.getSpawnX() + offsetX,
                        (int) batBuilder4.getSpawnY() + offsetY),
                true, true);

        BoxFactory.AutonomousBoxBuilder batBuilder5 = new BoxFactory.AutonomousBoxBuilder();
        Entity verticalBat1 = batBuilder5
                .moveX(3f + offsetX, 3f + offsetX).moveY(19f + offsetY, 25f + offsetY)
                .texture("images/flying_bat.atlas")
                .speed(4f)
                .build();
        spawnEntityAt(verticalBat1, new GridPoint2(
                        (int) batBuilder5.getSpawnX() + offsetX,
                        (int) batBuilder5.getSpawnY() + offsetY),
                true, true);
    }
```
<img width="1653" height="617" alt="image" src="https://github.com/user-attachments/assets/0a6212bd-f995-4699-98c9-338dfc90fb1b" />
