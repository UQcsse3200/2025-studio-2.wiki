To test the traps, both the TrapFactory class and the TrapComponent component need to be tested.

***
## TrapFactory class
Since the TrapFactory class only creates one type of trap currently, only one function, `createSpikes()` needs to be tested. This test involves the instantiation of a SpikeTrap object, and checking it has all the required components (TextureRenderComponent, PhysicsComponent, ColliderComponent, and TrapComponent). This test has been implemented. JUnit tests for other types of traps or more specific attributes have not yet been implemented, as the traps are not yet this customisable. 
### `createSpikes()`
Tests that the entity has the correct components. Did not test properties of components (the address of the TextureRenderComponent, body type of PhysicsComponent, stats of TrapComponent) as these are subject to change in sprint 2.

## TrapComponent component
This component handles collisions (proximity-based) with the player and a trap (any) entity. The tests focus on confirming the player takes damage when contacting the trap.
### `damage()`
Observe that when the trap's `damage` method is called, it correctly reduces the colliding player's health.