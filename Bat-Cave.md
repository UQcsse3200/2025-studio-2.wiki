The **Bat Cave** is a puzzle area encountered by the player in Level 1 The Depths.  

It is located in the upper-left corner of the Level 1 map (see plan below) and can be reached by a series of platforms and movement challenges.  

Several [bats](https://github.com/UQcsse3200/2025-studio-2.wiki.git) are flying around inside this cave.
If the player touches (collides) with a bat, they are knocked back and lose 5 health. 

The player may avoid entering this room, but there is a power-up reward for those who dare to brave its dangers. <br>

<img width="850" height="600" alt="Level 1 The Depths" src="https://github.com/user-attachments/assets/2192aa2e-426e-4b44-8d1c-9b3bb1a04be2" /><br>
__Plan provided by Levi (Team 1 Player) to design committee on 10 September.__
<br>

## Implementation

The collection of bat objects flying in this room is located in the spawnLevelOneBatRoom() method within the game area.

```java
public void spawnLevelOneBatRoom() {

        int offsetX = 0;
        int offsetY = 3;

        BoxFactory.AutonomousBoxBuilder batBuilder1 = new BoxFactory.AutonomousBoxBuilder();
        Entity lowHorizontalBat = batBuilder1
                .moveX(1f + offsetX, 5f + offsetX).moveY(4f + offsetY, 4f + offsetY)
                .texture("images/flying_bat.atlas")
                .tooltip("Beware! These bats bite and knock you back. Stay clear!",
                        TooltipSystem.TooltipStyle.WARNING)
                .speed(4f).damage(5).knockback(4).build();
        spawnEntityAt(lowHorizontalBat, new GridPoint2(
                (int) batBuilder1.getSpawnX() + offsetX,
                (int) batBuilder1.getSpawnY() + offsetY),
                true, true);

        BoxFactory.AutonomousBoxBuilder batBuilder2 = new BoxFactory.AutonomousBoxBuilder();
        Entity highHorizontalBat2 = batBuilder2
                .moveX(1f + offsetX, 5f + offsetX).moveY(14f + offsetY, 14f + offsetY)
                .texture("images/flying_bat.atlas")
                .speed(3f).damage(5).knockback(4).build();
        spawnEntityAt(highHorizontalBat2, new GridPoint2(
                (int) batBuilder2.getSpawnX() + offsetX,
                (int) batBuilder2.getSpawnY() + offsetY),
                true, true);

        BoxFactory.AutonomousBoxBuilder batBuilder3 = new BoxFactory.AutonomousBoxBuilder();
        Entity rightZigzagBat1 = batBuilder3
                .moveX(3f + offsetX, 5f + offsetX).moveY(4f + offsetY, 7f + offsetY)
                .texture("images/flying_bat.atlas")
                .speed(2f).damage(5).knockback(4).build();
        spawnEntityAt(rightZigzagBat1, new GridPoint2(
                (int) batBuilder3.getSpawnX() + offsetX,
                (int) batBuilder3.getSpawnY() + offsetY),
                true, true);

        BoxFactory.AutonomousBoxBuilder batBuilder4 = new BoxFactory.AutonomousBoxBuilder();
        Entity leftZigzagBat2 = batBuilder4
                .moveX(1f + offsetX, 3f + offsetX).moveY(2f + offsetY, 7f + offsetY)
                .texture("images/flying_bat.atlas")
                .speed(3f).damage(5).knockback(4).build();
        spawnEntityAt(leftZigzagBat2, new GridPoint2(
                        (int) batBuilder4.getSpawnX() + offsetX,
                        (int) batBuilder4.getSpawnY() + offsetY),
                true, true);
    }
```
