# Overview
A trap is an entity that damages and knocks back the player upon collision. It is used in the puzzles to create areas the player cannot pass through.
Each trap has:
* Visual texture based on its type (currently, only Spikes exist)
* ColliderComponent to detect player collision
* Static physics body to ensure it cannot move
* A damage method that is called when collisions are detected.\
`TrapComponent` contains the logic for the trap behaviour, and each type is created with TrapFactory. Collisions are detected and triggered by ObjectContactListener (via setPlayerInRangeOfTrap), and then damage method is called.
* A rotation attribute indicating the degrees anticlockwise to rotate the trap from an upward-facing orientation.

## Design
The traps are rendered with 16x16 pixel-art pngs in the agreed-upon style of the game.

<img width="128" height="128" alt="spikes_sprite" src="https://github.com/user-attachments/assets/2d70dadc-8531-4c61-ac42-a5557160f19a" />

More designs are planned for different trap types, and design refinement is still in progress.

## Expected Behaviour
Traps will be placed throughout game levels. Whenever a player collides with a trap, they will lose life and be knocked back to a safe position designated by safeSpot.

## Example Usages
### Spawn a trap
To spawn a spike trap:

```
Entity spikes = TrapFactory.createSpikes(new Vector2(x, y), 0f);
spawnEntityAt(spikes, new GridPoint2(x, y), true,  true);
```


* createSpikes() parameters are the (x, y) Vector2 co-ordinate at which to respawn the player on collision with trap, and the rotation (as a float) in degrees anti-clockwise. For well-defined collisions, rotation should be a multiple of 90.
* Note that no other types of trap exist yet

## Class UML Diagram
<img width="1017" height="766" alt="Trap Entity" src="https://github.com/user-attachments/assets/f772b0c6-68fd-4bb2-948d-984dce92073c" />
