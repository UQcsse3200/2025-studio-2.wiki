# Overview
The pressure plate is an entity that the player (and boxes with the box-only pressure plate) can interact with by walking/landing on top of, and which triggers other events within the game. The pressure plate is only activated if the player is standing ON the red activation area, and will not activate if they walk into it from the side or from above. The pressure plates are linked to volatile appearing platforms (see [Volatile Platforms](https://github.com/UQcsse3200/2025-studio-2/wiki/Volatile-Platforms)) and to ladders that extend when the plate is pressed, and go back up when the plate is released. 

There are two variants:
* **Standard Plate:** Triggers on player or any collider
* **Box-Only Plate:** Only player, movable boxes and weighted boxes activate it (to add an extra difficulty to the the levels in making the player have to have the correct box in the correct place)

_Currently only the box only pressure plates are in the game, so this wiki will focus solely on that entity._

Each pressure plate has:
- Visual texture based on its pressed state (pressed or released)
- Collision detection for detecting player or box collisions and validating them
- Event emissions when toggled (platePressed and plateReleased)
- Internal tracking of all entities currently pressing the plate (activePressing list) to determine when it should be released
- Automatic reset functionality (resetPlate()) to restore unpressed state if needed

The logic is handled by BoxPressurePlateComponent and the entity itself is created through the PressurePlateFactory method createBoxOnlyPlate(). The collision detection is handled by the ColliderComponent and in isValid() in BoxPressurePlateComponent.

## Design
The textures are pixel art pngs of a pressure plate and a corresponding pressed pressure plate. The art was created in pixel art and in red and dark colours to be aligned with the agreed design style of the overall game.

**Unpressed Plate**

<img width="210" height="80" alt="plate" src="https://github.com/user-attachments/assets/9e3f15ae-63c2-4abd-b0d6-b13ae6f1dd31" />

**Pressed Plate**

<img width="210" height="80" alt="plate-pressed" src="https://github.com/user-attachments/assets/8393207e-5574-4f80-b13b-25d85de1a751" />


Each plate uses a scaled static body collider to ensure that only entities directly above (within a small horizontal range) can activate it. Internally, BoxPressurePlateComponent checks that the pressing entity is above the plate and horizontally aligned (deltaX < 0.75) so that it can only be pressed from the red activation area, and not from the legs of the plate. Only then will it toggle the pressed state and trigger the corresponding event.

## Expected Behaviour
Players will encounter box-only pressure plates throughout the level that are connected to puzzle elements (volatile platforms and ladders).
When the player stands on top of the plate, or when a weighted box or moveable box is placed on it, the plate is visually pressed down and then when all entities leave the plate it returns to the unpressed texture.

* For pressure plate linked to volatile platform (in level 1) pressing the plate will make a platform appear, and stepping off the plate makes the platform disappear as in the video below


https://github.com/user-attachments/assets/dd117138-4912-4d9b-b29a-c5b80b72b083


* For ladder connected pressure plates, putting a box or the player on the plate will make the ladder extend downwards so the player can climb it and progress in the level. When the box or player is removed and the plate is released the ladder disappears as in the video below


https://github.com/user-attachments/assets/873da1cb-fdc2-4e50-97b7-29bbf6e41f24


## Example Usages
### **Spawn a pressure plate**
To spawn a pressure plate in a level:
```java
Entity pressurePlate = PressurePlateFactory.createBoxOnlyPlate();
pressurePlate.addComponent(new TooltipSystem.TooltipComponent("Push to release ladder", TooltipSystem.TooltipStyle.DEFAULT));
spawnEntityAt(pressurePlate, new GridPoint2(2, 4), true, true);
```

### **Spawn a pressure plate linked to a volatile platform**
To spawn a pressure plate and automatically link it an appearing platform:
```java
Entity pressurePlatePlatform = PlatformFactory.createPressurePlatePlatform();
pressurePlatePlatform.setScale(2f,0.5f);
spawnEntityAt(pressurePlatePlatform, new GridPoint2(32,17), true, true);

Entity plate = PressurePlateFactory.createBoxOnlyPlate();
plate.addComponent(new TooltipSystem.TooltipComponent("Platform Plate\nPress to reveal platform", TooltipSystem.TooltipStyle.DEFAULT));
spawnEntityAt(plate, new GridPoint2(24, 13), true, true);

pressurePlatePlatform.getComponent(VolatilePlatformComponent.class).linkToPlate(plate);
```
The final line links the pressure plate to the platform so it will automatically appear and disappear on pressure plate press and release (see [Volatile Platforms](https://github.com/UQcsse3200/2025-studio-2/wiki/Volatile-Platforms) for more information on how this works).

### **Listening for pressure plate events**
To implement the pressure plate so you can use its press to trigger other events:
* add an event listener in the desired class to change (i.e. in platforms) as follows:
```java
entity.getEvents().addListener("PlatformAppear", this::onAppear);
entity.getEvents().addListener("PlatformDisappear", this::onDisappear);
```
where onAppear and onDisapper are methods
* Then implement the listener as follows:
```java
platform.getEvents().addListener("platePressed", () -> {
        entity.getEvents().trigger("PlatformAppear");
});
pressurePlate.getEvents().addListener("plateReleased", () -> {
        entity.getEvents().trigger("PlatformDisappear");
});
```
where entity is the desired entity to change

## Class UML Diagram

<img width="1167" height="678" alt="image" src="https://github.com/user-attachments/assets/ba45f670-6824-44ac-8e88-615ef15a6798" />

## Sequence Diagram
```mermaid
sequenceDiagram
    participant GameArea
    participant PressurePlateFactory
    participant TextureRenderComponent
    participant PhysicsComponent
    participant ColliderComponent
    participant BoxPressurePlateComponent
    participant BoxOrPlayerEntity

    GameArea->>PressurePlateFactory: createBoxOnlyPlate()
    PressurePlateFactory->>TextureRenderComponent: addComponent(TextureRender)
    PressurePlateFactory->>PhysicsComponent: addComponent(Physics)
    PressurePlateFactory->>ColliderComponent: addComponent(Collider)
    PressurePlateFactory->>BoxPressurePlateComponent: addComponent(BoxPressurePlateComponent)
    PressurePlateFactory-->>GameArea: return PlateEntity

    GameArea->>GameArea: spawnEntityAt(PlateEntity, position)

    BoxOrPlayerEntity->>BoxPressurePlateComponent: collide 
    BoxPressurePlateComponent->>BoxPressurePlateComponent: setEntityOnPlate(BoxOrPlayerEntity, true)
    BoxPressurePlateComponent->>GameArea: trigger("platePressed")

    BoxOrPlayerEntity->>BoxPressurePlateComponent: leave
    BoxPressurePlateComponent->>BoxPressurePlateComponent: setEntityOnPlate(BoxOrPlayerEntity, false)
    BoxPressurePlateComponent->>GameArea: trigger("plateReleased")
```

### Links to Pressure Plate Code:

* [Pressure Plate Factory](source/core/src/main/com/csse3200/game/entities/factories/PressurePlateFactory.java)
* [Pressure Plate Component](source/core/src/main/com/csse3200/game/components/PressurePlateComponent.java)
* [Box Pressure Plate Component](source/core/src/main/com/csse3200/game/components/BoxPressurePlateComponent.java)
* [Object Contact Listener](source/core/src/main/com/csse3200/game/physics/ObjectContactListener.java)