# Overview
Here are advanced animations of Enemy for better game experience.

All enemies share a common 
* atlas files(source/core/assets/images/drone.atlas) 
* an animation Controller（source/core/src/main/com/csse3200/game/components/npc/DroneAnimationController.java）

## Design

**teleport:**
* base drone teleport:

![teleBase](https://github.com/user-attachments/assets/264cd2bd-8066-4eff-9502-ec1bbc399d22)

* Bomber teleport:

![teleBomber](https://github.com/user-attachments/assets/b190355f-aaf1-44aa-b083-5e01bf2c1658)

**Bomber:**

![bomber](https://github.com/user-attachments/assets/85c31cdc-fb59-47e7-b302-c674e5850149)

**Bomber chase:**

![bscan](https://github.com/user-attachments/assets/b235bae2-5729-4c56-a0ab-78112b79dd56)

**self explosion/destruction**

![drone_explosion](https://github.com/user-attachments/assets/5d73f1de-83c3-4898-bb41-a6a9372753a9)

## Furture design
Here are more options in the future:

<img width="241" height="441" alt="image" src="https://github.com/user-attachments/assets/b75975b4-a089-4fc2-bb65-c4a0d7a59a3c" />
<img width="130" height="441" alt="image" src="https://github.com/user-attachments/assets/336656f2-4ddb-46b4-9544-dfff3bafacaf" />
<img width="559" height="147" alt="image" src="https://github.com/user-attachments/assets/75ebfef5-c58b-4bfc-8bc4-9313954e995f" />
<img width="920" height="136" alt="image" src="https://github.com/user-attachments/assets/ac9e5d17-3497-4d20-a1f0-2d524b09da40" />

open resources came from https://pixie.haus/

## To add animation
1. use website [Piskel](https://www.piskelapp.com) to edit and export img files with formed index name and put into source/core/assets/commodore64/raw/drone.
2. run PackDroneAtlas to pack drone's atlas file automatically.
3. register in animation Controller and implement animations in relevant codes.
