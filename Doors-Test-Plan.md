To test the door system, both the `DoorComponent` and its integration with key pickups and the player’s `InventoryComponent` need to be tested. The core flow is collision-driven: keys are collected via a collectable collision, doors check for a matching key on collision, and doors unlock (and consume the key) when requirements are met. Tests use JUnit assertions as the primary oracle. The test plan for each individual path is shown below.

## DoorComponent

Since the door logic branches on key presence and consumption, two primary paths need to be tested: (1) colliding without the correct key keeps the door locked, and (2) colliding with the correct key unlocks the door and consumes that key. A supporting path verifies that collecting a key via the actual pickup flow adds it to the player’s inventory prior to door interaction.

### collideWithoutKey\_doorRemainsLocked

Used a player entity without keys and a door requiring `"pink-key"`. Triggered the collision by firing the `collisionStart` event on the door with the player as the other collider. Observed via JUnit that `DoorComponent.isLocked()` remains `true`, confirming that doors do not unlock without the required key.

### collectingKey\_addsToInventory

Spawned a `"pink-key"` collectable and triggered the `collisionStart` event on the key with the player. Observed via JUnit that `InventoryComponent.hasItem("pink-key")` becomes `true`, confirming that keys are added to inventory through the real pickup path.

### collideWithKey\_unlocksDoor\_andConsumesKey

Ensured the player first collected `"pink-key"` through the pickup flow (as above) and verified inventory presence. Spawned a door requiring `"pink-key"` and asserted it starts locked. Triggered the `collisionStart` event on the door with the player. Observed via JUnit that `DoorComponent.isLocked()` becomes `false` (door unlocked) and that `InventoryComponent.hasItem("pink-key")` becomes `false` (key consumed), confirming correct unlock-and-consume behaviour on collision with the matching key.
