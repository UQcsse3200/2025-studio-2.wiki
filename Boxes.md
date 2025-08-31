## Box Types
Boxes are static or moveable objects that can be found in various locations on the game map. They may be used in puzzles or for other tasks.

The type or behaviour of a box can be easily distinguished by its colour.  This allows a player to quickly recognise and interact with it while traversing the map.   
Image | Box Type   | Box Colour | Purpose                                                                                  |
------|------------|------------|------------------------------------------------------------------------------------------|  
![white_box](https://github.com/user-attachments/assets/e483a260-c432-4f97-af1a-756393c082b9)| Static     | White      | Stationary box used as a stable step, to block movement, or to hide from security lights |
![blue_box](https://github.com/user-attachments/assets/0cbda8d7-b325-4db8-8847-b5da74c55bd8)| Moveable   | Blue       | Moveable box that can be pushed or lifted by the player |
![orange_box](https://github.com/user-attachments/assets/fb10b0a3-ddd5-4748-9e54-5f1c81978fcf)| Autonomous | Orange | Box that automatically moves along a predefined path |
![red_box](https://github.com/user-attachments/assets/5f2e9871-b23f-4aff-b7f5-8949e78859c7)| Explodable | Red        | Careful!  These are known to explode  (not yet implemented) |

## Video
<a href="https://youtu.be/Sn-CMdhg2zw">
  <img src="https://github.com/user-attachments/assets/2ba85203-0ed0-4f29-8f53-f0f9cd284aa8" width="200" height="220" alt="Box demo" />
</a>

## Implementation Details
All box entities are created in the `BoxFactory` class and rendered using a 2d pixel image in .pgn format.  

**Static Box**  
Physics body type:  StaticBody  
Collider layer:  OBSTACLE    
Scale:  Half a world unit  

**Moveable Box**  
Physics body type: DynamicBody  
Collider layer:  OBSTACLE, with density, friction and restitution configured in preparation for gravity / falling mechanics  

**Autonomous Box**   
Physics body type: KinematicBody  
Collider layer: OBSTACLE  
Scale:  Half a world unit  
Movement: Moves automatically along a predefined horizontal path.  Not affected by gravity or collisions.    

**Explodable Boxes** 
(To be implemented)

## How to Spawn Boxes During Development
Boxes can be manually set to spawn at various coordinates at the start of the game, via the `ForestGameArea.spawnBoxes()` method.  
Boxes are spawned for demonstration purposes at the moment.  Their final placement in the game will change.  
The call to `spawnBoxes()` can be commented out to remove the boxes from the game screen during development. 

