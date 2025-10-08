# Signpost Test Plan
To test signposts the SignpostFactory class needs to be tested to ensure full coverage. As stated in the signpost wiki, they are decorative entities that are used to guide the player only and have no interactions, and this behaviour needs to be confirmed so they don't interfere with other aspects of the game.

## SignpostFactory class
This factory is responsible for creating signpost entities each displaying a directional arrow (up, down, left, or right). If an invalid direction is specified, a standard signpost is created. Each signpost includes a TextureRenderComponent configured to render on layer 0, ensuring it appears behind all other entities.

As signposts are purely decorative they contain no physics or collider components and do not have collision or interaction logic.

```createSignpost```

This is the sole method in the SignpostFactory, responsible for constructing a signpost entity with the correct texture based on the given direction. It was tested through multiple tests to ensure consistent behaviour for valid and invalid inputs.

The following unit tests confirm correct functionality:

* createSignpost_upHasTextureRenderComponent() verifies that a signpost created with the "up" direction includes a valid TextureRenderComponent and that the entity can render correctly with the up arrow texture

* createSignpost_downHasTextureRenderComponent() verifies that a signpost created with the "down" direction includes a valid TextureRenderComponent and that the entity can render correctly with the down arrow texture

* createSignpost_leftHasTextureRenderComponent() verifies that a signpost created with the "left" direction includes a valid TextureRenderComponent and that the entity can render correctly with the left arrow texture

* createSignpost_rightHasTextureRenderComponent() verifies that a signpost created with the "right" direction includes a valid TextureRenderComponent and that the entity can render correctly with the up arrow texture

* createSignpost_invalidDirectionDefaultsToStandard() verifies that a signpost created with the a non valid direction includes a valid TextureRenderComponent and that the entity can render correctly with the standard signpost texture

* createSignpost_textureRenderComponent_isLayerZero() confirms that all signpost textures render on layer 0, keeping them behind other entities.

All of the above mentioned behaviours were also observationally tested by spawning each type of signpost in the game and verifying visually that they don't interact with anything else and that all other entities pass in front of them.