
Pressure Plates Test Plan

To test the pressure plates, the PressurePlateComponent, the BoxPressurePlateComponent (box-only variant), and the PressurePlateFactory must be covered. Door integration (via events to DoorComponent/DoorControlComponent) and collisions detected through the game’s contact system must also be validated to ensure the right entities can (and can’t) press plates.

⸻

PressurePlateComponent class

This class contains the core plate logic (pressed/unpressed state, texture swap, and event emission). Most coverage is via unit tests, with visual checks in game.

create

No specific logic; covered indirectly by factory tests.

onBeginContact / onEndContact

Unit: PressurePlateComponentTest
•pressesWhenColliderProvided() – verifies a contact sets pressed=true and emits the “plateToggled(true)” event.
•releasesWhenColliderEnds() (add if not present) – verifies leaving contact sets pressed=false and emits “plateToggled(false)”.

Visual: Step on/off an existing player plate (e.g., Level One area) and confirm the linked door opens and then re-closes after its timer.

setTextures

Visual: Confirm plate swaps between unpressed and pressed textures when state changes.

isPressed / setPressed

Unit support: used as assertions in tests above to confirm state changes.

⸻

BoxPressurePlateComponent class (box-only)

Extends/uses base plate logic but restricts who can press. Only movable boxes should trigger it; player and other entities must not.

canPressBy(entity)

Unit: BoxPressurePlateComponentTest
•canPressBy_withBox_returnsTrue() – entity with box component/tag allowed.
•canPressBy_withPlayer_returnsFalse() – player cannot press.

onBeginContact / onEndContact (box-only behaviour)

Unit: BoxPressurePlateComponentTest
•onBeginContact_withBox_setsPressed_andEmits() – pressed=true, event fired once.
•onBeginContact_withPlayer_doesNothing() – remains unpressed.
•onEndContact_withBox_releases_andEmits() – pressed=false when box leaves.
•repeatedContacts_doNotDuplicateEvents() – debounces duplicate “pressed” events while box stays overlapping.

Visual: In ForestGameArea, push the movable box onto the new plate:
•Door opens immediately on press, shows tooltip “Door unlocked” once.
•Removing the box closes the door immediately.

⸻

PressurePlateFactory class

Ensures entities are built with correct components and physics/collider setup.

createPressurePlate()

Unit: PressurePlateFactoryTest (or extend existing factory tests)
•TextureRender, Physics (StaticBody), Collider (sensor), and PressurePlateComponent present.
•Collider on PhysicsLayer.OBSTACLE.
•Default scale set.

createBoxOnlyPlate()

Unit: PressurePlateFactoryTest
•Same component checks as above, but with BoxPressurePlateComponent.
•Verifies textures assigned (unpressed/pressed).

Visual: Plates spawn where expected in Forest area (near the movable box), render correctly, and interact with the door.

⸻

Door integration (events)

Plates emit plateToggled(boolean). Doors listen and call openDoor() / closeDoor().

Unit (lightweight/mocked):
	•	emitsOpen_onPress() / emitsClose_onRelease() in BoxPressurePlateComponentTest – verify plate fires event; a test listener records the calls.

Visual:
•Box on plate → door opens; tooltip shows once.
•Box off plate → door closes immediately (no 10-second window on box-only plate).
•Timer/player plate elsewhere still behaves as before (auto-close after ~10s).

⸻

ObjectContactListener / collision pathway

Collision routing is exercised mainly through the plate components.
Visual only:
•Player standing on box-only plate does not press it.
•Movable box overlapping plate does press it.
•Other entities (enemies, moving platforms) do not trigger.

⸻

How to run tests

# from repo root
./gradlew :core:test --tests "*PressurePlateComponentTest*"
./gradlew :core:test --tests "*BoxPressurePlateComponentTest*"
./gradlew :core:test

Test reports: source/core/build/reports/tests/test/index.html

⸻

Manual test checklist (ForestGameArea)
•Player cannot trigger box-only plate.
•Movable box triggers press; door opens; “Door unlocked” tooltip appears once.
•Removing box closes door immediately.
•Quick nudge: door only stays open while box overlaps (no timer).
•Edge contact vs full overlap behaves consistently (press only on real overlap).
•Existing timer/player plate elsewhere still works (auto-closes after ~10s).

⸻

Relevant files (links)
•src/main/com/csse3200/game/components/PressurePlateComponent.java
•src/main/com/csse3200/game/components/BoxPressurePlateComponent.java
•src/main/com/csse3200/game/entities/factories/PressurePlateFactory.java
•src/main/com/csse3200/game/areas/ForestGameArea.java (spawn code & wiring)
•Tests:
•src/test/com/csse3200/game/components/PressurePlateComponentTest.java
•src/test/com/csse3200/game/components/BoxPressurePlateComponentTest.java (box-only; includes event/eligibility tests)

⸻

Out of scope for this sprint
•Audio cues, chained plates/puzzles, save/load persistence of plate state.