## Overview  
A death zone is a static hazard that instantly defeats the player (or enemy) upon contact. It cannot be destroyed, damaged, or avoided once touched, and it typically resets the player to a safe position. Death zones are invisible by default but can optionally display a texture for debugging or design purposes.  

## Implementation  

### Structure  
- **DeathZoneComponent**: Extends `CombatStatsComponent`, overrides health/damage methods to make the zone invincible and always lethal.  
- **ColliderComponent**: Defines the physical boundary that detects collisions with entities.  
- **PhysicsComponent**: Ensures the death zone is static and immovable.  
- **DeathZoneFactory**: Provides a method to spawn a configured death zone.  

### Entity Composition  

```java
entity.addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
      .addComponent(new ColliderComponent())
      .addComponent(new DeathZoneComponent(resetPos));
```

## Expected Behaviour

- A death zone is spawned at a defined map position with a fixed size.
- On collision with the player:
    - The player's CombatStatsComponent.hit() is called.
    - The player is reset to a safe position.
- Death zones are indestructible: they cannot be damaged, healed, or disabled.

## Design

Death zones are usually placed at map bottoms, pits, or other "fail state" areas. By default they are represented as invisible colliders in the game world.
They are sized via their collider box and can cover entire map edges or small, specific trap areas.
**Invisible death zone (default):**
- Collider only, no texture.
**Visible death zone (example texture):**
- May use textures for debugging or visual effects.

## Extensibility

- **Visuals:** Add a TextureRenderComponent for spikes, lava, or electricity styles.
- **Reset Behaviour:** Update DeathZoneComponent to trigger custom respawn logic, animations, or sound effects.
- **Damage Rules:** Extend damage() to apply different effects (e.g., poison zones, instant respawn).
- **Scaling:** Adjust collider box size and alignment to fit level design.
- **Events:** Fire custom events on collision (e.g., log death count, trigger sounds).

## Example Usage
[running-6358.mp3](https://github.com/user-attachments/files/22761937/running-6358.mp3)

### Spawn Death Zone

```java
Entity deathZone = DeathZoneFactory.createDeathZone(new GridPoint2(5, 0), new Vector2(5, 10));
spawnEntityAt(deathZone, new GridPoint2(5, 0), true, true);
```

### Manual Damage Trigger

```java
ColliderComponent collider = player.getComponent(ColliderComponent.class);
deathZone.getComponent(DeathZoneComponent.class).damage(collider);
```