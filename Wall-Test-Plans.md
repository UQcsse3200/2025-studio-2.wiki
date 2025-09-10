## Test Plan Overview
This test plan verifies that the `WallComponent` functions as intended: blocking movement, remaining static, and ignoring unrelated events.

## Unit Tests
1. **Component Attachment Test**  
   Verify that `WallComponent` is correctly attached to the entity.
2. **Physics Presence Test**  
   Ensure a `PhysicsComponent` is present and configured as static.
3. **Collision Blocking Test**  
   Simulate player/enemy movement into the wall and confirm movement is blocked.
4. **Event Immunity Test**  
   Trigger unrelated events and confirm no change in wall state.

## Integration Tests
1. **Player Collision Integration**  
   Ensure player movement stops at wall boundaries.
2. **Enemy Pathfinding Integration**  
   Ensure AI pathfinding routes around walls.
3. **Map Placement Test**  
   Verify walls appear in correct positions when loaded from map data.

## Edge Cases
- Wall placed at map boundary.
- Multiple walls placed adjacent to each other.
- Wall with zero-size collision box (should be flagged as invalid).

## Expected Results
- Walls remain static and immovable.
- All relevant entities are blocked by wall collisions.
- No unintended reactions to unrelated events.
