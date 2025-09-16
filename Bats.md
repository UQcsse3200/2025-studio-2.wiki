## Location

Bats naturally live in the underground levels through which the player needs to travel.  Currently they can be encountered in Level One.  

## Player Interaction
They don't intentionally chase the player, but they are often territorial while flying horizontally, vertically or diagonally through their natural habitat.

If the player disturbs (collides with) them on platforms or other areas, they will **bite** the player causing 5 damage (configurable).<br> 
They can also deliver a **knock back** which might cause the player to lose their footing and fall.

Some bats are known to gather in the [Bat Cave](https://github.com/UQcsse3200/2025-studio-2/wiki/Bat-Cave) on Level 1 where the player can also retrieve a power-up.

## Bat Movement
A bat's position, movement bounds, speed and direction is configurable via the `AutonomousBoxBuilder` in the `BoxFactory` class.  
Bats fly along a defined path using `AutonomousBoxComponent` methods.  Their movement is not affected by player collisions or gravity.  <br>
```java
    /**
     * Updates the box's position every frame based on its movement bounds and speed.
     * <p>
     * This box moves horizontally and/or vertically.  When it reaches a boundary, the
     * direction is reversed. <br>
     * This method is called automatically once per frame.
     */
    @Override
    public void update() {
        if (physics == null) return;

        float deltaTime = Gdx.graphics.getDeltaTime();
        float x = physics.getBody().getPosition().x;
        float y = physics.getBody().getPosition().y;

        x = updateHorizontalPosition(x, deltaTime);
        y = updateVerticalPosition(y, deltaTime);

        physics.getBody().setTransform(x, y, 0);

        // Flips image left when moving horizontally right to left
        AnimationRenderComponent animator = entity.getComponent(AnimationRenderComponent.class);
        if (animator != null) {
            animator.setFlipX(directionX < 0);
        }
    }
```

## Bat Animation
The bat animation is implemented using the autonomous box system and using an 8-frame pixel atlas packaged by GDX Texture Packer. <br>
**Source:** The bat pixels are made available under licence for personal or commercial use without redistribution <br>
by **Michi Todemann** at [https://todemann.itch.io/bat](https://todemann.itch.io/bat).  

<img width="450" height="448" alt="Allbats" src="https://github.com/user-attachments/assets/b1b3f9e5-8180-4d0d-959a-ab6e6eb73878" />

### Videos of Bat Animation
[2D Bat Animation](https://youtu.be/neAoi-3NSTo)<br>
[Watch Bats Flying](https://youtu.be/GVB2Za12Wvo)

## Realistic Flight
To display realistic flight, the bat sprite was reversed when the bat flies from the right side of the screen to the left.   
This was achieved in code by creating a new `setFlipX()` method in `AnimationRenderComponent` that flips the sprite horizontally by changing its X scale to be negative.  Junit tests were also implemented for this new method. 
```java
  /**
   * Flips the entity horizontally by adjusting its X scale.
   *
   * @param flip whether to flip the entity horizontally
   */
  public void setFlipX(boolean flip) {
      Vector2 scale = entity.getScale();
      entity.setScale(flip ? -Math.abs(scale.x) : Math.abs(scale.x), scale.y);
  }
```

## Spawn Flying Bats
The spawnLevelOneBatRoom() method spawns several flying bats in the [Bat Cave](https://github.com/UQcsse3200/2025-studio-2/wiki/Bat-Cave) by calling the autonomousBoxBuilder's build() method in BoxFactory. 
Each flying bat can be spawned at coordinates provided on creation, and a number of other attributes can be specified if default values are not sufficient.  Offset positions have been provided for easy of moving a collection of bats to a different location on the map:  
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
