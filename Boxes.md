## Box Types
Boxes are static or moveable objects that can be found in various locations on the game map. They may be used in puzzles or for other tasks.

The type or behaviour of a box can be easily distinguished by its colour.  This allows a player to quickly recognise and interact with it while traversing the map.   
Image | Box Type   | Purpose                                                                                  |
------|------------|------------------------------------------------------------------------------------------|  
<img width="32" height="32" alt="cube" src="https://github.com/user-attachments/assets/695b7264-640e-411c-8e48-e112eafe5811" />| Moveable   | Moveable box that can be pushed or lifted by the player |
<img width="32" height="32" alt="heavy-cube" src="https://github.com/user-attachments/assets/22ab698a-ce1c-4fbc-95d2-651f73103486" />| Weighted | Moveable box which has a slightly higher gravity and can be used on pressure plates|
<img width="32" height="32" alt="mirror-cube-off" src="https://github.com/user-attachments/assets/ba6e86c5-b9d2-4169-b121-b4f79d172020" />| Reflector | Moveable box which has the ability to reflect [[Lasers!]]
![orange_box](https://github.com/user-attachments/assets/fb10b0a3-ddd5-4748-9e54-5f1c81978fcf)| Autonomous | Box that automatically moves along a predefined path  (See also [Bats](https://github.com/UQcsse3200/2025-studio-2.wiki.git)) |

## Implementation Details
All box entities are created in the `BoxFactory` class and rendered using a 2d pixel image in .pgn format.  
All boxes are scaled to half a world unit.

**Moveable Box**  
* Physics body type: DynamicBody  
* Collider layer: `OBSTACLE`, with density, friction and restitution configured in preparation for gravity / falling mechanics  
* Player can push box automatically with their body (no interaction other than collision required)
* Player can lift or drop the box by interacting with it (pressing 'E')
* Once lifted, the box is carried around the player until dropped by the player
* Can be used by the player as moveable puzzle pieces or to access hard-to-reach areas 
* When lifting the box it moves around the player in the direction of the mouse cursor
* When dropped off of the map the box returns to its original position

**Weighted Box**
* Similar to a normal moveable box but with a higher gravity
* Can be used to press down pressure plates
* Otherwise as all the same settings/interactions as a regular box

**Reflector Box**
* Similar to the other moveable box types
* Has the physics layer: `LASER_REFLECTOR`, which is able to reflect the laser beams
* The box is semi-transparent in the middle and glows when touching a laser

**New Autonomous Box - Updated in Sprint 2**<br>
Now fully configurable via new **AutonomousBoxBuilder** in BoxFactory (uses the _**Builder Pattern**_):<br>  
* Horizontal/vertical movement bounds  
* Speed  
* Scale  
* Damage  
* Knockback  
* Texture (supports png or atlas for annimations)  
* Tooltip text<br>

The autonomous box was refactored using the _**Builder Pattern**_ because that pattern allows default values to be set for some arguments, minimising the number of parameters that need to be provided for each instance.  The additional components on the box which implement functionality such as damaging and knocking back the player, as well as providing more precise positioning and directional control, greatly increased the paramaters needing to be set. <br>

This box forms the basis of the [flying bats](https://github.com/UQcsse3200/2025-studio-2.wiki.git) in the Level One game area.  
Using the builder pattern means the AutonomousBoxBuilder can also be used to build other autonomously moving entities in the game by configuring their specific movement, sprint images/animations or other attributes. 

**Explodable Boxes** 
It was intended that these boxes could play a role in clearing paths or uncovering items, or damaging the player via a promity or timed event.  However as there is no specific puzzle requiring their implementation, they have not yet been implemented. A single image for the box remains in the code, and their information remains in this wiki page in the event they are implemented in future sprints. 

## Class UML Diagram (Sprint 2)
The Class UML Diagram was updated to take into account the Refactored classes and extra components used.
<img width="989" height="1097" alt="UML Class 2" src="https://github.com/user-attachments/assets/6beac069-cca5-4fdb-a344-eda5f7a192e8" />


## Class UML Diagram (Sprint 1) - Redacted
The relationships relating to the classes implemented or updated in Sprint 1 for Task Ticket #7 are:
* `BoxFactory` has an 1 to many **association** with `Entity` because every factory method can create many entities. 
* An`Entity` has a `TextureRenderComponent`, `ColliderComponent`, and `PhysicsComponent` establishing the entity's behaviour (**composition**).
* An `Entity` may also have a `MoveableBoxComponent` or `AutonomousBoxComponent` which **inherit** from `Component`.  
* `ObjectContactListener` **inherits** from the interface `ContactListener` (_Astah is not allowing the insertion of a dotted line for inheritance_)
* `ObjectContactListener` has a 1 to many **association** with `Entity` because it interacts with an entity's components.

<img width="650" height="600" alt="image" src="https://github.com/user-attachments/assets/d731c6e0-a76e-463f-9d96-618a0d45fe2d" />


## ObjectContactListener and Boxes

The `ObjectContactListener` class is responsible for detecting collisions between the player and in-game objects, including boxes.  
When a player moves within range of a moveable (blue) box, the listener notifies the box via the `MoveableBoxComponent.setPlayerInRangeOfBox()` method. A player can only interact with the box (pressing 'E' to lift/drop) when they are within the required range for that interaction.  
_Code in ObjectContactListener has been updated from initial code (ButtonContactListener) written by Alice (Team 3)_

## How to Spawn Boxes 
Boxes can be spawned in using the `BoxFactory`. All different boxes have a different creation method, an example of these can be seen below:

```java
// to spawn the normal boxes
Entity normalBox = BoxFactory.createMoveableBox();
// to spawn the weighted boxes
Entity weightedBox = BoxFactory.createWeightedBox();
// to spawn the reflector boxes
Entity reflectorBox = BoxFactory.createReflectorBox();
```