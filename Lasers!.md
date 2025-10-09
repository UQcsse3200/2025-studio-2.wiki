# Overview

Lasers are a puzzle entity that projects a beam of light into the level. The lasers can collider/be blocked by most surfaces but can also be reflected by mirrors. The lasers can also damage the player when running into them and deals some knockback too. The main calculations for the laser collision points are done by the `LaserEmitterComponent` and the rendering of the laser lines between each of the points are done by the `LaserRenderComponent`.

# Design

Most of the designs for the laser entities are heavily inspired by the designs seen in the game portal. 

## Laser Emitter

The laser emitter itself is a constant looping animation which can be seen below. It then has an added red glow when the laser is operating using the `ConeLightComponent`. The laser beam then has a "glow" effect which is just a slightly transparent outer red layer around the solid center beam. This doesn't use the cone lights (as cool as it would look) as there's no way to do this nicely without spawning a lot of entities.

![pixil-gif-drawing](https://github.com/user-attachments/assets/b682a2cf-82cd-4f73-88d0-e3a002b7d541) <img width="400" height="369" alt="image" src="https://github.com/user-attachments/assets/247160a8-c713-4e89-b671-a118af43ea55" /> 

## Laser Detector

The laser detector consists of a "detector" part which is semi-transparent and then a solid small plate which the "detector" itself sits on. When the laser hits the entity on the correct collider it locks the hit light onto the center of the detector which shines through the transparent part making it look illuminated. 

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/08da72b7-9091-41bc-803e-1fbc8cb9caff" /> <img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/4a58d7dd-dd44-43d0-8a98-b4f88aecbca8" />


# Spawning

## Laser Emitters

The laser can be spawned in using the `LaserFactory` which creates a laser emitter entity. The initial direction of the laser emitter can be entered as a input but if none is specified then it defaults to `0f` which is facing to the right. An example of how to spawn in a laser can be seen below:

```java
Entity laser = LaserFactory.createLaserEmitter(-45f);
spawnEntityAt(laser, new GridPoint2(10, 10), true, true);

```

Here a new laser is being spawned facing towards south-east.

The lasers can also be enabled/disabled by using:
```java
// to enable
laser.getEvents().trigger("enable");
// to disable
laser.getEvents().trigger("disable");
```

## Laser Detectors

The laser detectors can be spawned in using the `LaserDetectorFactory`. They also only take one argument being the direction at which they should be placed at, if the direction is left blank the angle defaults to `0f` which is the laser detector standing upright. An example of spawning them in can be seen below:

```java
Entity laserDetector = LaserDetectorFactory.createLaserDetector(45f);
spawnEntityAt(laser, new GridPoint2(20, 10), true, true);
```

Here a new laser detector is being spawned where the tip of the detector is facing north-west.

When the laser touches the detector, the detector entity trigger a corresponding event, the event is only triggered once when the state of the detector changes. The two events can be listened to like so:

```java
// to listen for start detection
laserDetector.getEvents().addListener("detectingStart", /* -- RUN CODE -- */);
// to listen for stop detection
laserDetector.getEvents().addListener("detectingStop", /* -- RUN CODE -- */);
```

# Laser Emitter Summary (nerd stuff)

The laser emitter essentially is responsible for generating a list of ordered points where at which the laser beam collides with a surface. It then determines if the surface is a reflector or a blocking physics layer and either runs the calculation again or simply stops and finalises the positions list. Here is a more in-depth description of the process:

## Initial startup

Firstly we start off by getting the initial point of the laser which is offset by a set value (to centre the beam with the entity texture), this initial position is then added to the list as our starting point. The direction of which the laser is initially travelling in is also captured and normalised.

```java
    // add initial point
    Vector2 start = entity.getPosition().cpy().add(0.5f, 0.5f); // offset to centre
    positions.add(start.cpy());
    Vector2 dirVec = new Vector2(1f, 0f).rotateDeg(dir).nor();
```

## Main calculation loop

We then initialise some variables to keep track of the distance remaining, the amount of rebounds done and also a list of `Entity` objects to keep track of reflectors hit (as they need to be sent event triggers at the end of the loop). The main loop then starts to calculate the positions. The max end position is calculated by adding the normalised direction vector scaled by the remaining distance. We then use the `PhysicsEngine.raycast()` method to determine if any collider was hit between the start pos and end pos, if nothing is hit then it means the laser has only travelled through empty space meaning the max end position calculated can be added to the list and then the loop can be broken out of (as the laser has reached its max distance). However if something was hit we then must start to perform some of the harder calculations.

Firstly, to minus the distance travelled from the remaining distance. This is done by doing a simple vector calculation to get the distance between the start point and the hit point from the raycast, this distance is then subtracted from our remaining distance. At this stage we now add the hit point from the raycast to the positions list as the only remaining cases are either hitting a blocker or reflector. The collider hit then needs to be classified so we can determine the next set of calculations to run. We do this by grabbing the category bits from the collider and then running some bitmasking operations to check what category the collider is in. 

## If reflector

If the collider happens to be a reflector (`PhysicsLayer.LASER_REFLECTOR`), then we can perform the vector reflection calculation. This follows the following equation:

$$
\mathbf{r} = \mathbf{d} - 2(\mathbf{d} \cdot \mathbf{n}) \mathbf{n}
$$

This equation takes $\mathbf{d}$, the current impact vector of the laser, and $\mathbf{n}$, the normal to the surface of the collider just hit (which can be retrieved from the raycast operation using `hit.normal`), and calculates the new reflected direction vector of the laser $\mathbf{r}$. This is then normalised and used as the next direction within the calculation loop. The new start position is then set to be the hit position on the reflectors surface but offset slightly to avoid re-collisions. Here is also where the rebounds are increased as well as the reflector entity being added to the `reflectorsHit` list for later use.

## If blocker

Alternatively if a reflector is not hit (meaning its a blocker) we run through a slightly different course of calculations. Firstly, determine if the blocker is a laser detector (as they have slightly different interaction functionality) and change trigger the detector accordingly. Then update the hit light child entity position on the end of the laser, if the hit collider is a player then attempt to damage the player too. And because a blocking collider was hit, the loop is broken here as no more calculation need to be performed.

After exiting the main calculation loop, we send off the corresponding triggers to the reflector surfaces to update their status.

## Sequence diagram

[to be inserted]

# Laser Rendering Summary

The laser rendering is performed by a separate component `LaserRenderComponent` where it takes the list of positions generated by the `LaserEmitterComponent` and rendered lines between the points. The laser lines are first rendered with a layer of slightly transparent brighter red "glow" layers which increase in opacity as they move closer to the center of the laser beam. Then a thick solid red line in rendered in the middle. This gives the effect that the laser is glowing around the edges without actually using any lighting tricks from the Box2DLights library. The draw method itself makes the laser line by stretching a 1x1 pixel (made using the `Pixmap` system) and scales it to the correct thickness, length and direction. 

# Class Diagram


