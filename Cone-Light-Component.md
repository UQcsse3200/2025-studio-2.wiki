## Overview
The `ConeLightComponent` can be added to an entity of which you would like to add a cone light source to. It produces a singular light cone defined by set parameters. The components main function is to store and interface with a `ConeLight` object from the Box2DLight library.

## Light Params
The `ConeLightComponent` stores these values as private variables but they are also stored within the `ConeLight` object itself. Various getter and setter methods also exist for interfacing with these values. The values consist of the following:
- **Rays:** The amount of light rays the light source will produce (the resolution of the light)
- **Color:** A Gdx Color object (not a java.awt Color) which store the color data for the light
- **Distance:** The distance of light of which the cone will produce from the initial position
- **Direction Degree:** The direction of which the light points in (from -180 to 180), A value of 0 points to the right
- **Cone Degree:** The angular width of the cone (from 0 to 180)

There are also a few other internal variables used to do movement calculations on the cone:
- **Velocity:** The kinetic velocity being applied to the cone light (units/sec)
- **Angular Velocity:** The rotational velocity being applied to the cone (deg/sec)
- **Follow Entity:** A boolean if the light is to follow the entity it is attached to

## Updating the ConeLightComponent
Within the update function three main things are done, updating the rotation, kinematic motion, and following the host entity. It does this by getting dt (time passed) from the time source registered with the service locator and then using simple movement formulas it calculates the corresponding values for the direction degree and entity position.