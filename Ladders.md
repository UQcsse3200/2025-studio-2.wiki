# Overview
A ladder is an entity in the game that allows the player to climb up/down to different parts of the level. It cannot be collided with by the player or by NPCs.

# Implementation
## Structure
* TextureRenderComponent Component that makes the ladder visible in the game.
* LadderComponent Extends `Component`, Component that is added to an entity so that it can be identified as a ladder for player movement functionality.
* ColliderComponent: Defines the physical boundary that detects collisions with entities. For ladders, this is set to NONE so that the player doesn't collide with the ladder and can move in front of it to climb it.
* PhysicsComponent: Ensures the ladder is static and immovable. 
* A single in game ladder is made up of multiple 1x1 ladder entities stacked on top of each other. e.g. for a 5 units high ladder start at position (1, 3), therer are 5 ladder entities at positions (1, 3) (1, 4), (1, 5), (1, 6), (1, 7).

# Entity Composition

The individual ladder entities are made with the following components:

```java
Entity ladder = new Entity().addComponent(new TextureRenderComponent("images/ladder.png"))
    .addComponent(new PhysicsComponent())
    .addComponent(new ColliderComponent().setLayer(PhysicsLayer.NONE))
    .addComponent(new LadderComponent());
```

The main ladder entity that is spawned in, which is responsible for spawning all of the other ladder rungs has the following composition:

```java
Entity ladder = new Entity();
ladder.addComponent(new AnchorLadderComponent(id, height, offset));
```

# Expected behavior
* Ladders are spawned at the defined locations on the game level with a fixed size.
* When a player is in front of a ladder:
  *  If the player presses the UP key (and there is space), they move up the ladder.
  *  If the player presses the DOWN key (and there is space), they move down the ladder.
  *  If the player releases the UP or DOWN key, they stop moving and stay on the ladder.
  *  If the player moves in a way that isn't up or down, the 'let go' of the ladder.

# Design
A each ladder has a simple ladder texture so that it can be visible in the game area. Ladders are placed in areas where the player needs to move up or down in order to complete the puzzle. Every ladder is the same width, and the height of each ladder varies based on how high it needs to be for a given puzzle.

# Extensibility
* **Visuals:** Texture can be changed to whatever is deemed appropriate for the game/level theme. e.g. ladder, elevator, gravity well, etc.  
* **Movement behavior:** Update ladder specific movement controls for preferred movement physics around ladders.
* **Events:** Update collider settings to allow for changes to the ladder mid-game. e.g. ladder breaks when player is on it for too long, ladder appears after player activates a button, etc.

# Example usage

Param | Description |
------|------------------|
String `id` | the provided id of the ladder so all the rungs can be connected |
int `height` | the total height of the ladder |
int `offset` | the offset of visible ladder rungs (if it is to be made extended) |

```java
Entity ladder = LadderFactory.createLadderBase("lower", 10, 3);

spawnEntityAt(ladder, new GridPoint2(10, 10), false, false);
```

this spawns a ladder with the id `"lower"` with a total height of `10` and having only `3` rungs visible initially
 