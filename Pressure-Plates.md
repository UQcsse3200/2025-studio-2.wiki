Pressure Plates

Goal: floor switches that trigger when boxes are on them. Players/NPCs don’t activate the box-only plate.

Overview
	•	Two variants:
	•	Standard Plate – triggers on player or any collider (used for doors).
	•	Box-Only Plate – only movable boxes activate it (blue box). Player is ignored.
	•	Emits a plateToggled event (boolean pressed) you can wire to doors, platforms, or puzzles.
	•	Visuals swap between unpressed and pressed sprites.

In-game Locations
	•	Forest demo area:
	•	Movable blue box spawns at (17,17).
	•	Box-only plate spawns near it at (16,17).
	•	Standard plate used for the timed door puzzle is near the top area.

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
	•	Spawning (example area):
	•	ForestGameArea → spawnBoxOnlyPlate() and spawnPressurePlates()
	•	Collision hook: ObjectContactListener (detects begin/end contact and informs plate)

Quick paths (core):

source/core/src/main/com/csse3200/game/entities/factories/PressurePlateFactory.java
source/core/src/main/com/csse3200/game/components/PressurePlateComponent.java
source/core/src/main/com/csse3200/game/components/BoxPressurePlateComponent.java
source/core/src/main/com/csse3200/game/areas/ForestGameArea.java
source/core/src/main/com/csse3200/game/physics/ObjectContactListener.java

How it Works
	1.	Contact begins → plate gathers colliders overlapping its sensor.
	2.	Filtering:
	•	Standard plate: accepts player or box.
	•	Box-only plate: accepts only entities tagged as “movable box” (component/layer check).
	3.	If at least one valid collider is on the plate → pressed:
	•	swaps sprite to pressed
	•	triggers plateToggled(true)
	•	(optional) shows a tooltip like “Door unlocked”
	4.	When the last valid collider leaves → unpressed:
	•	swaps sprite to unpressed
	•	triggers plateToggled(false)

Usage

Spawning

// Standard (anybody can press)
Entity plate = PressurePlateFactory.createPressurePlate();
spawnEntityAt(plate, new GridPoint2(x, y), true, true);

// Box-only (ONLY movable boxes can press)
Entity boxOnly = PressurePlateFactory.createBoxOnlyPlate();
spawnEntityAt(boxOnly, new GridPoint2(16, 17), true, true);

Wiring to Doors

plate.getEvents().addListener("plateToggled", (Boolean pressed) -> {
  if (pressed) door.getEvents().trigger("openDoor");
  else         door.getEvents().trigger("closeDoor");
});

UI Tooltip (optional)

Add to the plate you want to explain:

plate.addComponent(new TooltipSystem.TooltipComponent("Door unlocked", TooltipSystem.TooltipStyle.SUCCESS));

Configuration
	•	Textures: via PressurePlateComponent#setTextures(unpressed, pressed)
	•	Physics: Static body + sensor collider on OBSTACLE layer (can’t be pushed; only detects overlap)
	•	Scale: default 1f (adjust per area tiles)

Events
	•	plateToggled(boolean pressed)
	•	true: at least one valid activator on the plate
	•	false: none

Testing

Unit Tests (core, run with Gradle)
	•	PressurePlateComponentTest – sprite/state & event emission
	•	BoxPressurePlateComponentTest – accepts boxes, ignores player
(You can filter to plate tests)

./gradlew :core:test --tests "*PressurePlate*Test"



Manual / Visual
	•	Forest area
	•	Push the blue movable box onto the box-only plate → plate presses, door/platform reacts.
	•	Stand on the box-only plate as the player → nothing happens.
	•	Step on a standard plate → should press and trigger its target.
	•	Confirm tooltip “Door unlocked” appears if configured.

Design Notes
	•	Why sensor collider? Plate should not block movement, only detect overlap.
	•	Box-only safety: Uses component/layer check to avoid false positives (player/enemies).
	•	Multiple activators: State stays pressed while any valid collider remains on top.

Troubleshooting
	•	Plate never presses: confirm the entity on it has the movable box component/layer (for box-only).
	•	No reaction: ensure your listener is attached to the same plate instance, and the target (door/platform) listens for openDoor/closeDoor or your custom event.
	•	Textures don’t change: verify the two image paths exist and are loaded by the area’s resource pack.

Future Enhancements
	•	Multi-pressure puzzles (require N plates pressed simultaneously).
	•	Weighted plates (require heavy boxes).
	•	Timed release plates (auto-unpress after delay even if still occupied).

Related Links
	•	Commits (feature branch)
	•	https://github.com/UQcsse3200/2025-studio-2/commit/cdef9dd
	•	https://github.com/UQcsse3200/2025-studio-2/commit/9cc01d0
	•	https://github.com/UQcsse3200/2025-studio-2/commit/a5d1597
	•	https://github.com/UQcsse3200/2025-studio-2/commit/bde0a42
	•	Branch history
	•	https://github.com/UQcsse3200/2025-studio-2/commits/feat/box-pressure-plate/

⸻
