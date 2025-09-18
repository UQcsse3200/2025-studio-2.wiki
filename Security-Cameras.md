## Overview

Security cameras are a new type of entity which are able to dynamically move and detect a target entity. They consist of two main modes, panning and tracking, ore detail into each mode can be found below. Once detected the camera triggers an event which can be listened for. To ease the process of setting up a listener each camera is assigned an ID string and is then registered with the `SecurityCamRetrievalService` allowing global access to a hash map of key-value pairs storing the ID as the key and camera entity as the value.

## Security Camera Modes

### Panning

The camera is in panning mode when the specified target entity is not within the detection light cone. Within this mode, the light cone will pan left and right at a constant angular velocity (which is defined on creation and can be changed with a setter method). The bounds of the panning task is defined by a start and end degree value, currently these are just set to `-135°` to `-45°` but can also be changed in the `LightingDefaults` static class. 

### Tracking

Once the target entity enters the light cone and is detected, the light will turn red and begin to move towards the target. The light cone will move with an increasing velocity calculated using a constant angular acceleration (which is also defined within the `LightingDefaults` class). The cone will also stay within the previously defined bounds of a start and end degree. Once the target leaves the detection cone it will return to panning mode from its current position and continue in the direction it was last moving in. Overall it gives the camera a lifelike feel with the dynamic movements.

### Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant gloop as GameLoop
    participant pan as PanningTaskComponent
    participant lens as Lens (Entity)
    participant detect as ConeDetectorComponent
    participant light as ConeLight
    participant phys as PhysicsEngine
    participant target as Player (Entity)
    

    gloop->>+detect: update()
    detect->>+light: getCentredPosition()
    light-->>-detect: Entity position
    detect->>+target: getCentredPosition()
    target-->>-detect: Entity position
    detect->>detect: check range and angle
    alt occlusion check
        detect->>+phys: raycast to target
        phys-->>-detect: hit or none
        detect->>detect: set detection flag
    end
    detect-)-lens: trigger detection event
    
    gloop->>+pan: update()
    pan->>+detect: isDetected()?
    detect-->>-pan: true/false
    
    alt detected
        pan->>pan: compute target angle
        pan->>pan: adjust speed
        pan->>pan: clamp within arc
        pan->>light: set tracking direction deg
    else not detected
        pan->>pan: sweep arc
        pan->>light: set panning direction deg
    end
    pan->>-lens: update position
```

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

The `SecurityCameraFactory` currently consists of three single static methods which are responsible for assembling a new security camera entity. The method and arguments can be seen here:

### `createSecurityCamera()`

Argument | Description |
---------|-------------|
`Entity` target | The target entity to be detected by the security camera |
`float` angularVelocity | The constant angular velocity at which the light cone moves at |
`String` id | The ID associated with security camera to be registered with the retrieval service |

### `createSecurityCamera()`

Argument | Description |
---------|-------------|
`Entity` target | The target entity to be detected by the security camera |
`float` angularVelocity | The constant angular velocity at which the light cone moves at |
`float` rotation | The rotational angle at which to place the camera at |
`String` id | The ID associated with security camera to be registered with the retrieval service |

### `createStaticSecurityCam()`

Argument | Description |
---------|-------------|
`Entity` target | The target entity to be detected by the security camera |
`float` dist | The distance of the light rays from the camera |
`float` dir | The static direction which the camera will face in |
`float` rotation | The rotational angle at which to place the camera at |
`String` id | The ID associated with security camera to be registered with the retrieval service |

### Example:

```java
// This will create a standard security camera that does the normal panning/tracking tasks
Entity securityCamNormal = SecurityCameraFactory.createSecurityCamera(player, LightingDefaults.ANGULAR_VEL, "normal");
spawnEntityAt(securityCamNormal, new GridPoint2(20, 10), true, true);

// This will create a standard security camera but facing to the right (rotated 90 degrees anti-clockwise)
Entity securityCamRotated = SecurityCameraFactory.createSecurityCamera(player, LightingDefaults.ANGULAR_VEL, 90f, "rotated");
spawnEntityAt(securityCamRotated, new GridPoint2(64, 8), true, true);

// This will create a static security camera with no movement and also facing to the left with the light pointing straight left as well
Entity securityCamRotated = SecurityCameraFactory.createStaticSecurityCam(player, 15f, 180f, -90f, "static");
spawnEntityAt(securityCamRotated, new GridPoint2(42, 7), true, true);
```
This example would setup and register a new security camera with id `"test"` which moves at a constant angular velocity of the default value (`30f`) and is detecting the player.

```mermaid
sequenceDiagram
    autonumber
    participant GameArea
    participant factory as SecurityCameraFactory
    participant services as ServiceLocator
    participant lightSrv as LightingService
    participant engine as LightingEngine
    participant body as CameraBody (Entity)
    participant pan as PanningTaskComponent
    participant lens as Lens (Entity)
    participant light as ConeLightComponent
    participant detector as ConeDetectorComponent

    GameArea->>+factory: createSecurityCamera()
    factory->>+services: getLightingService()
    services-->>-factory: LightingService
    factory->>+lightSrv: getLightingEngine()
    lightSrv-->>-factory: LightingEngine
    factory->>+engine: getRayHandler()
    engine-->>-factory: RayHandler

    factory->>body: create new Entity
    factory->>body: addComponent(Texture)
    factory->>pan: create panning task
    body->>body: addComponent(pan)

    Note over pan: pan will spawn the lens<br/>and register it with EntityService

    pan->>lens: create lens Entity
    factory->>lens: addComponent(Light)
    factory->>lens: addComponent(Detector)
    factory->>lens: addComponent(Texture)

    detector-)lens: event addListener("targetDetected")
    detector-)lens: event addListener("targetLost")
    Note over lens,light: lens listens and<br/>changes light colour

    factory-->>-GameArea: returns CameraBody Entity
```

## Test Video

https://github.com/user-attachments/assets/83e1b2de-5155-4cf0-864b-bd2cf164d184

## Class Diagram

<img width="880" height="850" alt="SecurityCamera" src="https://github.com/user-attachments/assets/aeefc229-8fbc-430c-9b0c-d6e78effa9fc" />
