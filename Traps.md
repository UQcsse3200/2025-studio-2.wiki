# Overview
A trap is an entity that damages and knocks back the player upon collision. It is used in the puzzles to create areas the player cannot pass through.
Each trap has:
* Visual texture based on its type (currently, only Spikes exist)
* ColliderComponent to detect player collision
* Static physics body to ensure it cannot move
* A damage method that is called when collisions are detected
`TrapComponent` contains the logic for the trap behaviour, and each type is created with TrapFactory. Collisions are detected and triggered by ObjectContactListener (via setPlayerInRangeOfTrap), and then damage method is called.

## Design
The traps are rendered with 16x16 pixel-art pngs in the agreed-upon style of the game.

<img width="128" height="128" alt="spikes_sprite" src="https://github.com/user-attachments/assets/2d70dadc-8531-4c61-ac42-a5557160f19a" />

More designs are planned for different trap types, and design refinement is still in progress. For future implementation, some trap types (eg Spike) may have rotated options available, as well, but this is subject to further consideration.

## Expected Behaviour
Traps will be placed throughout game levels. Whenever a player collides with a trap, they will lose life and be knocked back to a previous safe position.

## Example Usages
### Spawn a trap
To spawn a spike trap:

```
Entity spikes = TrapFactory.createSpikes(new GridPoint2(x, y), new Vector2(x, y));
spawnEntityAt(spikes, new GridPoint2(x, y), true,  true);
```


* createSpikes() parameters are the (x, y) grid point co-ordinate at which the trap is being spawned, and the (x, y) vector co-ordinate where the player should be sent upon being damaged.
* Note that no other types of trap exist yet

## Class UML Diagram

<img width="1017" height="766" alt="image" src="https://github.com/user-attachments/assets/de112bb3-9bcf-4b82-af6a-b9f28d1ee023" />
