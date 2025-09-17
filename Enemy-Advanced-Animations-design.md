# Overview
Here are advanced animations of Enemy for better game experience.

All enemies share a common 
* atlas files(source/core/assets/images/drone.atlas) 
* an animation Controller（source/core/src/main/com/csse3200/game/components/npc/DroneAnimationController.java）

## Design

**teleport:**

**Bomber:**

**Bomber chase:**

**self explosion/destruction**

## Furture design
Here are more options in the future:
![option1](https://github.com/user-attachments/assets/b75975b4-a089-4fc2-bb65-c4a0d7a59a3c)
<img width="483" height="884" alt="image" src="https://github.com/user-attachments/assets/b75975b4-a089-4fc2-bb65-c4a0d7a59a3c" />
<img width="1840" height="273" alt="image" src="https://github.com/user-attachments/assets/ac9e5d17-3497-4d20-a1f0-2d524b09da40" />
<img width="260" height="884" alt="image" src="https://github.com/user-attachments/assets/336656f2-4ddb-46b4-9544-dfff3bafacaf" />
<img width="1118" height="294" alt="image" src="https://github.com/user-attachments/assets/75ebfef5-c58b-4bfc-8bc4-9313954e995f" />
open resources came from https://pixie.haus/

## To add animation
1. use website [Piskel](https://www.piskelapp.com) to edit and export img files with formed index name and put into source/core/assets/commodore64/raw/drone.
2. run PackDroneAtlas to pack drone's atlas file automatically.
3. register in animation Controller and implement animations in relevant codes.
