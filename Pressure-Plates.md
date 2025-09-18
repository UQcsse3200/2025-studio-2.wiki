
Pressure Plates

Overview
	•	Two variants:
	•	Standard Plate – triggers on player or any collider (used for doors).
	•	Box-Only Plate – only movable boxes activate it (player is ignored).
	•	Emits a plateToggled event (boolean pressed) that you can wire to doors, platforms, or puzzles.
	•	Swaps between unpressed and pressed sprites.

In-game Locations
	•	Forest demo area:
	•	Movable blue box spawns at (17,17).
	•	Box-only plate spawns near it at (16,17).
	•	Standard plate used for timed door puzzle is near the top area.

Assets
	•	images/pressure_plate_unpressed.png
	•	images/pressure_plate_pressed.png

Key Classes & Files
	•	Factory: PressurePlateFactory
	•	createPressurePlate() – standard plate
	•	createBoxOnlyPlate() – box-only plate
	•	Components:
	•	PressurePlateComponent – base logic & textures
	•	BoxPressurePlateComponent – filters activators to boxes only
	•	Example area: ForestGameArea → spawnPressurePlates() / spawnBoxOnlyPlate()
	•	Collision: ObjectContactListener

Paths:

source/core/src/main/com/csse3200/game/entities/factories/PressurePlateFactory.java
source/core/src/main/com/csse3200/game/components/PressurePlateComponent.java
source/core/src/main/com/csse3200/game/components/BoxPressurePlateComponent.java
source/core/src/main/com/csse3200/game/areas/ForestGameArea.java
source/core/src/main/com/csse3200/game/physics/ObjectContactListener.java

How It Works
	1.	Contact begins → plate tracks overlapping colliders (sensor).
	2.	Filtering:
	•	Standard plate: accepts player or box.
	•	Box-only plate: accepts only movable boxes (component/layer check).
	3.	If at least one valid collider is on the plate → pressed:
	•	change sprite to “pressed”
	•	trigger plateToggled(true)
	4.	When the last valid collider leaves → unpressed:
	•	change sprite to “unpressed”
	•	trigger plateToggled(false)

Usage

Spawning

// Standard plate (anyone can press)
Entity plate = PressurePlateFactory.createPressurePlate();
spawnEntityAt(plate, new GridPoint2(x, y), true, true);

// Box-only plate (ONLY movable boxes can press)
Entity boxOnly = PressurePlateFactory.createBoxOnlyPlate();
spawnEntityAt(boxOnly, new GridPoint2(16, 17), true, true);

Wiring to Doors

plate.getEvents().addListener("plateToggled", (Boolean pressed) -> {
  if (pressed) door.getEvents().trigger("openDoor");
  else         door.getEvents().trigger("closeDoor");
});

Optional Tooltip

plate.addComponent(new TooltipSystem.TooltipComponent(
  "Door unlocked", TooltipSystem.TooltipStyle.SUCCESS));

Configuration
	•	Textures: PressurePlateComponent#setTextures(unpressed, pressed)
	•	Physics: static body + sensor collider on OBSTACLE layer
	•	Default scale: 1f

Events
	•	plateToggled(boolean pressed)
	•	true: at least one valid activator on the plate
	•	false: none

Testing

Unit
	•	PressurePlateComponentTest – state, sprite swap, event emitted
	•	BoxPressurePlateComponentTest – accepts boxes, ignores player

Run:

./gradlew :core:test --tests "*PressurePlate*Test"

Manual
	•	Push the blue movable box onto the box-only plate → plate presses, target reacts.
	•	Stand on the box-only plate as the player → nothing happens.
	•	Step on a standard plate → presses and triggers its target.
	•	If enabled, tooltip “Door unlocked” appears on press.

Troubleshooting
	•	Plate never presses → confirm the collider is a movable box (for box-only).
	•	No reaction → ensure listener is attached and target listens for openDoor/closeDoor.
	•	Sprites don’t change → verify image paths and that textures are loaded in the area.

Related Links
	•	Branch history: https://github.com/UQcsse3200/2025-studio-2/commits/feat/box-pressure-plate