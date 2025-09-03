## Overview
The `LightFactory` class is used to create entities that hold a lighting component. Currently there's three types of default lights implemented in the factory but is subject to change later on. These lights include a plain static light, a rotating light with a fixed angular velocity, and a security light (which also has the detector component on it).

## Spawning the lights
Each of the three static methods in the factory all create and return the entity. They all have the same common inputs to setup the light:
- **Rays:** The amount of light rays the light source will produce (the resolution of the light)
- **Color:** A Gdx Color object (not a java.awt Color) which store the color data for the light
- **Distance:** The distance of light of which the cone will produce from the initial position
- **Direction Degree:** The direction of which the light points in (from -180 to 180), A value of 0 points to the right
- **Cone Degree:** The angular width of the cone (from 0 to 180)

The rotating light however has an extra field:
- **Angular Velocity:** The constant angular velocity applied to the cone each update (deg/second)

And the security light has extra fields too:
- **Target:** The target entity which the light is to detect
- **Occluder Mask:** The physics layer which can block the view of the security light (see more details in the detector component wiki)

## Example
Here's an example of spawning a security light which detects the player and uses `PhysicsLayer.OBSTACLE` as the occluder mask:
```java
private void spawnLights() {
    Entity securityLight = LightFactory.createSecurityLight(
            player,
            PhysicsLayer.OBSTACLE,
            128,
            Color.GREEN,
            10f,
            0f,
            35f
    );
    spawnEntityAt(securityLight, new GridPoint2(5, 5), true, true);
}
```

The light is initially green (as the current functionality just changes the light to red when something is detected) using 128 rays of light, a distance of 10, facing to the right (0 degrees) and the cone width being 35 degrees.