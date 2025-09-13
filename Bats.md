Bats naturally live in the underground levels through which the player needs to travel.  They don't intentionally chase the player, but they are often territorial while flying horizontally, vertically or diagonally through their natural habitat.

## Bat Annimation & Movement
Bats move horizontally and/or vertically along a defined path using the AutonomousBoxComponent.  Their movement is not affected by player collisions or gravity.  A bat's position, movement bounds, speed and direction is configurable via the AutonomousBoxBuilder in the BoxFactory.

The bat annimation is implemented using the autonomous box system and using an 8-frame pixel atlas. <br>
The bat pixels are made available under licence for personal or commercial use without redistribution by **Michi Todemann** at [https://todemann.itch.io/bat](https://todemann.itch.io/bat).
The sprite pixels are also reversed during horizontal movement from right to left.

<img width="255" height="255" alt="flying_bat_1" src="https://github.com/user-attachments/assets/fbc16b5d-6d9c-466b-86b7-4f1e3bb67892"/>

[2D Bat Annimation](https://youtu.be/neAoi-3NSTo)<br>
[Watch Bats Flying](https://youtu.be/GVB2Za12Wvo)

## Player Interaction
If the player disturbs (collides with) them on platforms or other areas, they will **bite** the player causing 5 damage (configurable).<br> 
They can also deliver a **knock back** which might cause the player to lose their footing and fall.

Some bats are known to gather in an area on Level 1 where the player can also retrieve a power-up.

## Spawning Bats During Development
Bats can be spawned manually at specific tile coordinates.  
