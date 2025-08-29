## Box Types
Boxes are static or moveable objects that can be found in various locations on the game map. They may be used in puzzles or for other tasks.

The type or behaviour of a box can be easily distinguished by its colour.  This allows a player to quickly recognise and interact with it while traversing the map.   
Image | Box Type   | Box Colour | Purpose                                                                                  |
------|------------|------------|------------------------------------------------------------------------------------------|  
![white_box](https://github.com/user-attachments/assets/e483a260-c432-4f97-af1a-756393c082b9)| Static     | White      | Stationary box used as a stable step, to block movement, or to hide from security lights |
| Moveable   | Blue       | Moveable box that can be pushed (implemented), pulled or lifted (not yet implemented) by the player |
| Explodable | Red        | Careful!  These are known to explode  (not yet implemented)                             |



<img width="32" height="32" alt="box_white" src="https://github.com/user-attachments/assets/e483a260-c432-4f97-af1a-756393c082b9" />
<img width="32" height="32" alt="box_blue" src="https://github.com/user-attachments/assets/0cbda8d7-b325-4db8-8847-b5da74c55bd8" />
<img width="32" height="32" alt="box_red" src="https://github.com/user-attachments/assets/5f2e9871-b23f-4aff-b7f5-8949e78859c7" />

## Implementation Details
All box entities are created in the `BoxFactory` class and rendered using a placeholder Pixmap texture.  

**Static Box**  
Physics body type:  StaticBody  
Collider layer:  OBSTACLE    
Scale:  Half a world unit  

**Moveable Box**  
Physics body type: DynamicBody  
Collider layer:  OBSTACLE, with density, friction and restitution configured in preparation for gravity / falling mechanics  

## How to Spawn Boxes During Development
One white box and one blue box are set to spawn at current coordinates (13, 13) and (17, 17) respectively.  
However the method call to `spawnBoxes()` within `ForestGameArea.create()` is commented out so that the boxes do not appear on the screen by default.    
Developers can temporarily uncomment the method call to interact with these boxes. 
