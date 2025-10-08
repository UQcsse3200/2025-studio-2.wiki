# Overview
The signpost is a decorative entity used to provide guidance to players throughout the tutorial level (level 1). It displays a wooden post with an arrow pointing in a specified direction (left, right, up, down, or no arrow if anything else is specified). Signposts are purely visual they cannot be interacted with or collided with by any entity. Their purpose is to assist players in navigation throughout the tutorial level without affecting gameplay mechanics.

Each signpost has:
* A texture corresponding to the specified direction (left, right, up, down) or a standard post if no valid direction is provided
* A TextureRenderComponent set to layer 0, ensuring the signpost renders behind all other entities
* No ColliderComponent or PhysicsComponent, meaning it does not block or interact with the player or any other entities

Signposts are created using the SignpostFactory, which constructs the appropriate entity and texture based on the input direction.

## Design
Each signpost uses a pixel-art style consistent with the game’s overall style.
The direction determines which texture file is used:  
Image | Signpost Direction   | 
------|------------|
<img width="132" height="149" alt="rightSignpost" src="https://github.com/user-attachments/assets/3bc867ba-60d2-456c-a5a9-bfc4aaefa66a" />| Right  |
<img width="132" height="149" alt="downSignpost" src="https://github.com/user-attachments/assets/f10c7b5c-cfe4-4bd0-9aaf-28280b6d5457" />| Down |
<img width="132" height="149" alt="leftSignpost" src="https://github.com/user-attachments/assets/a3609fad-fc48-47d6-9c07-6e34b9ec164f" />| Left |
<img width="132" height="149" alt="upSignpost" src="https://github.com/user-attachments/assets/29fc2319-2331-4b20-b732-a9c364f6a3d7" />| Up |
<img width="132" height="149" alt="signpost" src="https://github.com/user-attachments/assets/745290df-0674-40e4-99c2-5c90c2047404" /> | Standard|

## Expected Behaviour
When placed in the game world a signpost:
* Displays its directional arrow facing the specified direction
* Renders behind all other entities due to its texture layer setting
* Has no collision detection, meaning players can walk through it
* Cannot be interacted with during gameplay

**Video**

https://github.com/user-attachments/assets/0cdc6c1a-4346-45be-8553-1c14914c2382

## Example Usages
**To spawn a signpost**
```java
Entity rightSign = SignpostFactory.createSignpost("right");
spawnEntityAt(rightSign, new GridPoint2(8,4), true, false);
```
* "right" indicates to spawn a signpost with a right arrow. Left, right, up, down will create the respective signpost and anything else will create a blank/standard signpost
* The true in spawnEntityAt(sign,position,true,false) must always be true as this centres the x-axis of the texture, which ensures it spawns against the floor. Having this as false will mean the signpost will be hovering half a gridpoint above the floor


## UML Diagram

<img width="538" height="258" alt="image" src="https://github.com/user-attachments/assets/65ef1f55-1481-4f2e-b8f2-587d3d6961fa" />

## Sequence Diagram
```mermaid
sequenceDiagram
    participant GameArea
    participant SignpostFactory
    participant TextureRenderComponent

    GameArea->>+SignpostFactory: createSignpost(direction)
    SignpostFactory->>+TextureRenderComponent: addComponent(TextureRender (layer=0))
    SignpostFactory-->>-GameArea: return SignpostEntity

    GameArea->>GameArea: spawnEntityAt(SignpostEntity, position)
```