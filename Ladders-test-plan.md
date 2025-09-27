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
- **Variants**: Future ladder variants (broken ladders, button spawned ladders) can reuse this plan with variants specific tests included.  

---

## KeyboardPlayerInputComponent

This class has an existing `inFrontOfLadder()` method that checks whether the player is positioned in front of a ladder, in order to remove gravity and allow the player to climb the ladder.  This method was refactored to fix two bugs where: 
* the player and ladder positions were not lining up on the horizontal axis, causing the player to be able to climb the ladder whilst standing off to the right side; and
* not recognising that the player was standing in front of the ladder against after walking a short distance away and then returning. 

JUnit tests were not already in place for this method, so new junit tests will observe the following:

### inFrontOfLadder_alignedPlayerWithLadderBoundary()
When a player positioned at the horizontal centre of a ladder, with player top and bottom fully inside the ladder vertical bounds, it is observed that `inFrontOfLadder()` returns true, `onLadder` is set to true and `gravityForPlayerOff()` event is on.

### `inFrontOfLadder_outOfHorizontalRange()`
When a player is positioned to the left of the ladder by more than the allowed margin, the `inFrontOfLadder()` method returns false, `onLadder` is false and gravity remains enabled.

### `inFrontOfLadder_outOfVerticalRange()`
When a player is positioned above the top of the ladder, the `inFrontOfLadder()` method returns false and no ladder state is entered.

### `inFrontOfLadder_multipleLadders()`
When two ladders are created, one out of range and one within the player's range. Observe that inFrontOfLadder() returns true and gravity is disabled, confirming detection works when multiple ladders are present. 

### `inFrontOfLadder()_noLadders()`
When `inFrontOfLadder()` is called with an empty array, the return value is false and `onLadder` is not set.
