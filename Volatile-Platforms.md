# Overview
The Volatile Platform entity is a disappearing platform that becomes unstable when a player steps on it. After being stood on for a short period of time (its lifetime), the platform will break and disappear, removing both its texture and collider so the player falls through. After a set respawn delay, it will reappear and become solid again. These platforms add an extra layer of difficulty for the player as they progress through the level.

Volatile platforms can also be linked to pressure plates, in which case they will only appear when the plate is pressed and disappear when it is released. This allows them to be integrated into puzzles in the game along with pressure plates.

Each volatile platform has:
* A visible and hidden texture (platform / empty)
* A collider that is destroyed and recreated
* Lifetime and respawn delay values controlling timing
* Optional linking to a pressure plate

The platform logic is managed by VolatilePlatformComponent, and volatile platforms are created with PlatformFactory.createVolatilePlatform() or PlatformFactory.createPressurePlatePlatform(). When linked to a pressure plate, the platform subscribes to the plate’s platePressed and plateReleased events and updates its visibility accordingly.

## Design
The volatile platform visually matches other platforms but introduces animated breaking and timed disappearance. It uses two textures and a volatile_platform.atlas for break animation before disappearing:

**Platform**

<img width="200" height="56" alt="platform" src="https://github.com/user-attachments/assets/ad56a127-2a22-4dc5-a574-2f965a220689" />

**Empty**

_An invisible texture_

**Atlas**

<img width="280" height="350" alt="volatile_platform" src="https://github.com/user-attachments/assets/4c54ae5a-438a-4a22-80ef-2d3f2fffb674" />

Disappearing happens by destroying the fixture and collider and swapping the texture. When linked to a pressure plate, the platform starts invisible, becoming visible only when the plate is pressed (no animation of breaking involved).

## Expected Behaviour
_Expected behaviour of volatile platforms linked to pressure plates and a video of the interaction is in [Pressure Plates](Pressure-Plates) under Expected Behaviour_

For regular volatile platforms not linked to a plate when a player steps on it:
* It remains stable briefly and the animation of breaking begins
* After its lifetime passes, it finishes breaking and disappears (fixture destroyed and texture hidden).
* It respawns automatically after the respawn delay, restoring its collider and visible texture.

**Video**

https://github.com/user-attachments/assets/3f34fae9-de20-4e72-a5f1-b13af6feac4b

## Example Usages
_Example usages of volatile platforms linked to pressure plates including spawning the platform and linking to plates is in [Pressure Plates](Pressure-Plates) under Example Usages_

**Spawn a regular volatile platform**
```java
Entity volatile = PlatformFactory.createVolatilePlatform(3,1);
volatile.setScale(2f,0.5f);
spawnEntityAt(volatile, new GridPoint2(38,21),false, false);
```

* createVolatilePlatform(3, 1) makes the platorm dissapear after being stepped on for 3 seconds (lifetime), and respawn after 1 second (respawnDelay)
* .setScale(2,0.5) scales the volatile platform in the same way normal platforms are scaled i.e. x scaled by x2 and y scaled by x0.5

## Sequence Diagram
```mermaid
sequenceDiagram
    participant GameArea
    participant PlatformFactory
    participant TextureRenderComponent
    participant PhysicsComponent
    participant ColliderComponent
    participant AnimationRenderComponent
    participant VolatilePlatformComponent
    participant Player
    participant PressurePlate

    GameArea->>+PlatformFactory: createVolatilePlatform(lifetime, respawnDelay)
    PlatformFactory->>+TextureRenderComponent: addComponent(TextureRender)
    PlatformFactory->>+PhysicsComponent: addComponent(Physics)
    PlatformFactory->>+ColliderComponent: addComponent(Collider)
    PlatformFactory->>+AnimationRenderComponent: addComponent(AnimationRender)
    PlatformFactory->>+VolatilePlatformComponent: addComponent(VolatilePlatform)
    PlatformFactory-->>-GameArea: returns PlatformEntity

    GameArea->>GameArea: spawnEntityAt(PlatformEntity, position)

    Player->>VolatilePlatformComponent: collide
    VolatilePlatformComponent->>VolatilePlatformComponent: onCollisionStart()
    VolatilePlatformComponent->>VolatilePlatformComponent: start break timer

    Note over VolatilePlatformComponent: After lifetime expires<br/>platform disappears
    VolatilePlatformComponent->>ColliderComponent: destroyFixture()
    VolatilePlatformComponent->>TextureRenderComponent: setTexture("images/empty.png")

    Note over VolatilePlatformComponent: After respawnDelay<br/>platform reappears
    VolatilePlatformComponent->>ColliderComponent: create()
    VolatilePlatformComponent->>TextureRenderComponent: setTexture("images/platform.png")

    alt Linked to Plate
        PressurePlate->>VolatilePlatformComponent: trigger platePressed
        VolatilePlatformComponent->>VolatilePlatformComponent: setVisible(true)
        PressurePlate->>VolatilePlatformComponent: trigger plateReleased
        VolatilePlatformComponent->>VolatilePlatformComponent: setVisible(false)
    end
```