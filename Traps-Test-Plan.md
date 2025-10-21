To test the traps, both the TrapFactory class and the TrapComponent component need to be tested.

***
## TrapFactory class
Since the TrapFactory class only creates one type of trap currently, only one function, `createSpikes()` needs to be tested. This test involves the instantiation of a SpikeTrap object, and checking it has all the required components (TextureRenderComponent, PhysicsComponent, ColliderComponent, and TrapComponent). This test has been implemented. 
### `createSpikes()`
Tests that the entity has the correct components upon creation.

## TrapComponent component
This component handles collisions (proximity-based) with the player and a trap (any) entity. The tests focus on confirming the player takes damage when contacting the trap, regardless of the trap's rotation.
### `damage()`
Observe that when the trap's `damage` method is called and the player is on the spike-facing side of the trap, it correctly reduces the colliding player's health.