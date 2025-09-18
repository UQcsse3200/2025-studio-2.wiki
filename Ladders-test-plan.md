To achieve full coverage when testing the ladder entities, both the `LadderFactory` class and the `LadderComponent` class need to be tested.  
Ladders are static entities that allow the player to move upwards and downwards when they are in front of them. Since their behaviour is based on the player's position in the game area, the tests must verify that:  

1. The player can move up and down when in front of a ladder. 
2. The player cannot move up or down when they are not in front of a ladder.
3. Ladders are functional when 'entered' from any direction.

JUnit assertions are used as the primary oracle.  

---

## LadderFactory Class  

Coverage of the `LadderFactory` class is achieved by testing the `createStaticLadder` method. The method should return an entity with the correct components, physics setup, collider, and sprite.  

### createStaticLadder()  
- Verified via JUnit that the created entity contains:  
  - `PhysicsComponent` with `StaticBody` type  
  - `ColliderComponent` with no physics layer (physics layer set to NONE).
  - `LadderComponent` needed to be identified as a ladder.
  - `TextureRenderComponent` with the correct ladder sprite. 
- Observed that the texture sprite dimensions align with the entity scale.  

---

## LadderComponent Class  

This component simply allows a given ladder entity to be identified as a ladder to allow for specified player movement.  

### testLadderComponentIsAttached()  
- Confirm that a created ladder entity has the required ladder component class attached.

### testLadderHasPhysicsComponent()  
- Confirm that a created ladder entity has the required physics component.

### testPlayerNoCollide()  
- Confirm that the player is able to share the same x/y position as a ladder.

### testPlayerMoveVertical()
- Confirm that the player is able to move up or down the screen when they share the same x/y position as a ladder.
- Confirm that the player cannot move up or down the screen when they do not share the same x/y position as a ladder.

---

## Extensibility Tests (Future Work)  
- **Movement logic**: Add tests to confirm that the player moves up and down ladder when told to.  
- **Variants**: Future ladder variants (broken ladders, button spawned ladders) can reuse this plan with variants specific tests included.  

---