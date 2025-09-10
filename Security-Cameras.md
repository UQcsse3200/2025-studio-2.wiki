## Overview

Security cameras are a new type of entity which are able to dynamically move and detect a target entity. They consist of two main modes, panning and tracking, ore detail into each mode can be found below. Once detected the camera triggers an event which can be listened for. To ease the process of setting up a listener each camera is assigned an ID string and is then registered with the `SecurityCamRetrievalService` allowing global access to a hash map of key-value pairs storing the ID as the key and camera entity as the value.

## Security Camera Modes

### Panning

The camera is in panning mode when the specified target entity is not within the detection light cone. Within this mode, the light cone will pan left and right at a constant angular velocity (which is defined on creation and can be changed with a setter method). The bounds of the panning task is defined by a start and end degree value, currently these are just set to `-135°` to `-45°` but can also be changed in the `LightingDefaults` static class. 

### Tracking

Once the target entity enters the light cone and is detected, the light will turn red and begin to move towards the target. The light cone will move with an increasing velocity calculated using a constant angular acceleration (which is also defined within the `LightingDefaults` class). The cone will also stay within the previously defined bounds of a start and end degree. Once the target leaves the detection cone it will return to panning mode from its current position and continue in the direction it was last moving in. Overall it gives the camera a lifelike feel with the dynamic movements.

## Dynamically Moving Lens

The lens attached on the camera will also move left and right according to the light cones direction angle. The `x` position of the lens is updated constantly by calculating the new position based on the start and end bounds and also the current direction angle. This means the lens will adopt the same dynamic movement style as the light cone but just scaled down.

The lens itself is a separate entity which is spawned by the `ConeLightPanningTaskComponent` on construction. The lens components are then added within the `SecurityCameraFactory` which include the `ConeLightComponent` and also the `ConeDetectorComponent` so the light moves with the lens. Once the `create()` method is called on the `ConeLightPanningTaskComponent` the child lens entity is centred on the main body of the security camera and then registered with the `EntityService` creating the entity.

## Security Camera Retrieval Service

The `SecurityCamRetrievalService` is a new service which is created in each `MainGameScreen`. The main purpose is to store a reference to each lens entity paired with an ID as a key within a hash map. Now when initialising a new `ConeDetectorComponent` it needs to be given an ID which will be the security cameras ID. This is useful as it adds a global access point for all security camera entities allowing to easily setup event listeners. An example of how a listener can be setup can be seen below.

### Example:

```java
ServiceLocator.getSecurityCamRetrievalService().getSecurityCam("test")
      .getEvents().addListener("targetDetected", /*-- ACTIVATION CODE --*/);
```

In this example the ID of the security camera is `"test"`.

## Security Camera Factory

The `SecurityCameraFactory` currently consists of a single static method which is responsible for assembling a new security camera entity. It takes three arguments:

Argument | Description |
---------|-------------|
`Entity` target | The target entity to be detected by the security camera |
`float` angularVelocity | The constant angular velocity at which the light cone moves at |
`String` id | The ID associated with security camera to be registered with the retrieval service |

### Example:

```java
Entity securityLight = SecurityCameraFactory.createSecurityCamera(player, LightingDefaults.ANGULAR_VEL, "test");
spawnEntityAt(securityLight, new GridPoint2(20, 10), true, true);
```

This example would setup and register a new security camera with id `"test"` which moves at a constant angular velocity of the default value (`30f`) and is detecting the player.

## Test Video

https://github.com/user-attachments/assets/83e1b2de-5155-4cf0-864b-bd2cf164d184

## Class Diagram
[to be made]
