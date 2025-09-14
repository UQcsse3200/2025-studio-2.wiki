Bats naturally live in the underground levels through which the player needs to travel.  They don't intentionally chase the player, but they are often territorial while flying horizontally, vertically or diagonally through their natural habitat.

## Bat Movement
Bats move horizontally and/or vertically along a defined path using the AutonomousBoxComponent.  <br>
Their movement is not affected by player collisions or gravity.  <br>

A bat's position, movement bounds, speed and direction is configurable via the AutonomousBoxBuilder in the BoxFactory:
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
The sprite pixels are also reversed during horizontal movement from right to left.

<img width="255" height="255" alt="flying_bat_1" src="https://github.com/user-attachments/assets/fbc16b5d-6d9c-466b-86b7-4f1e3bb67892"/>

### Videos of Bat Animation
[2D Bat Animation](https://youtu.be/neAoi-3NSTo)<br>
[Watch Bats Flying](https://youtu.be/GVB2Za12Wvo)

## Player Interaction
If the player disturbs (collides with) them on platforms or other areas, they will **bite** the player causing 5 damage (configurable).<br> 
They can also deliver a **knock back** which might cause the player to lose their footing and fall.

Some bats are known to gather in an area on Level 1 where the player can also retrieve a power-up.

## Spawning Bats During Development
In Game Areas, bats can be configured and spawned manually at specific tile coordinates. <br>
Offset positions have been provided for easy of moving a collection of bats to a different location on the map:  
```java

    private static final String[] forestTextureAtlases = {
            // other atlases...
            "images/flying_bat.atlas"
    };

    public void spawnLevelOneBatRoom() {

        int offsetX = 0;
        int offsetY = 3;

        BoxFactory.AutonomousBoxBuilder batBuilder1 = new BoxFactory.AutonomousBoxBuilder();
        Entity lowHorizontalBat = batBuilder1
                .moveX(1f + offsetX, 5f + offsetX)
                .moveY(4f + offsetY, 4f + offsetY)
                .texture("images/flying_bat.atlas")
                .tooltip(
                        "Beware! These bats bite and knock you back. Stay clear!",
                        TooltipSystem.TooltipStyle.WARNING)
                .speed(4f)
                .damage(5)
                .knockback(4)
                .build();
        spawnEntityAt(lowHorizontalBat, new GridPoint2(
                (int) batBuilder1.getSpawnX() + offsetX,
                (int) batBuilder1.getSpawnY() + offsetY),
                true, true);

    }
```