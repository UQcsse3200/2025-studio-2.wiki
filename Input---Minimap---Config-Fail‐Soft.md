
Hardening: Input / Minimap / Config Fail-Soft

Owner: Abhiruder Solanki (@abhiruder)
Feature: #217 – Level/Puzzle Bug Fixes & Refactor
Status: Merged to team branch (PR #: TBD)

⸻

Summary

This change polishes and stabilises three core areas:
	1.	Player Input null-safety – Action checks no longer assume upgrade/components exist. Missing components no longer crash or soft-lock input.
	2.	Minimap defaults – Entities without renderable sprites now show a neutral default icon. Icon scale and alpha are clamped to safe bounds to avoid unreadable dots or overpowering markers.
	3.	Spawner/Config fail-soft – Unknown EntityType/EntitySubtype in JSON configs log a single warning and are skipped, allowing the rest of the level to load.

The work includes targeted unit tests and short wiki notes for maintainers.

⸻

Goals
	•	Prevent crashes when upgrades/components are absent or not yet initialised.
	•	Maintain readable, consistent Minimap output in edge cases (no sprite; bad icon sizing).
	•	Keep level loads resilient to config errors so designers can iterate without blocking the game loop.

⸻

Out of Scope
	•	No changes to bat damage or combat values.
	•	No changes to HUD hearts/half-hearts rendering logic (kept for future pass if needed).
	•	No new gameplay features; this is stability & UX hardening.

⸻

User-Visible Changes
	•	Minimap always shows an icon for entities, even when they lack a texture/sprite.
	•	Levels continue to load when a config references an unknown spawn type; a warning is recorded.
	•	Player actions (dash, glide, jetpack, etc.) do nothing if a required upgrade/component is missing—and do not error.

⸻

Design & Behaviour

1) Input: Upgrade/Component Null-Safety
	•	All action/ability checks guard against null component references and missing upgrades.
	•	Events are only fired if the prerequisite component/upgrade is present.
	•	Effects:
	•	Cleaner logs (no NPEs).
	•	Safer hot-reloading and level transitions where ordering previously caused rare input crashes.

Primary touchpoint:
source/core/src/main/com/csse3200/game/components/player/KeyboardPlayerInputComponent.java

⸻

2) Minimap: Default Icon + Clamping
	•	Default icon: Used when an entity has no renderable sprite/texture.
	•	Clamping: Icon scale and alpha are clamped to project defaults in MinimapComponent to ensure readability and visual consistency.
	•	Non-goals: This does not redesign the minimap; it only guarantees sane fallbacks.

Primary touchpoints:
source/core/src/main/com/csse3200/game/components/minimap/MinimapComponent.java
source/core/src/main/com/csse3200/game/rendering/HeadsUpDisplayFactory.java (wiring)

⸻

3) Spawner/Config Fail-Soft

When parsing JSON level configs:

Case	Example	Result
Unknown EntityType	"type": "TotallyNotAType"	Log one warning; skip spawning; continue load
Unknown EntitySubtype	"subtype": "wrong_subtype"	Log one warning; skip spawning; continue load
Valid type/subtype but missing optional fields	optional fields omitted	Use defaults where available; load continues

Primary touchpoints:
source/core/src/main/com/csse3200/game/entities/spawn/SpawnRegistry.java
source/core/src/main/com/csse3200/game/entities/configs/*.java (readers/DTOs)

Typical warning (single-line):
[SpawnRegistry] Unknown EntityType 'X' (config: level-one/config.json) — skipping.

⸻

File & Code Map (high-level)
	•	KeyboardPlayerInputComponent — guard checks for upgrades/components before firing events.
	•	MinimapComponent — default icon path; clamp helpers for scale/alpha.
	•	HeadsUpDisplayFactory — ensures default icon is registered and reachable.
	•	SpawnRegistry — fail-soft unknown types/subtypes with single warning.

⸻

Tests

New
	•	src/test/com/csse3200/game/components/minimap/MinimapComponentTest.java
	•	Default icon is used when no sprite is present.
	•	Scale/alpha clamped to expected bounds.

Updated
	•	src/test/com/csse3200/game/entities/spawn/SpawnRegistryTest.java
	•	Unknown type/subtype → warning emitted once; load continues.
	•	src/test/com/csse3200/game/entities/spawn/EntitySubtypeTest.java
	•	src/test/com/csse3200/game/entities/configs/LevelConfigTest.java
	•	src/test/com/csse3200/game/components/player/KeyboardPlayerInputComponentTest.java
	•	Input actions are no-ops (and safe) when prerequisites are missing.

⸻

Manual QA Checklist

Minimap
	•	Spawn an entity with no sprite → a neutral icon appears at readable size/alpha.
	•	Scale/alpha never produce microscopic or fully opaque markers.

Spawner/Config
	•	Introduce an intentionally wrong EntityType/EntitySubtype in a test config:
	•	Level still loads; one warning is logged; all valid spawns appear.

Input
	•	Temporarily remove an upgrade (e.g., dash) and press its key:
	•	No crash, no error spam; action is safely ignored.

⸻

Risks & Mitigations
	•	Risk: Hidden typos may silently skip spawns.
Mitigation: Single, clear warnings include file and key; tests cover the path.
	•	Risk: UI default icon could clash with existing styling.
Mitigation: Neutral shape/colour; clamped presentation; easy to theme later.

⸻

Performance Notes
	•	Guard checks and clamping are O(1) and negligible.
	•	Fail-soft path avoids partial initialisations that previously caused follow-on errors.

⸻

Backward Compatibility
	•	Existing valid configs and entities behave the same.
	•	Invalid configs no longer halt level load; they surface as warnings.

⸻

Future Work
	•	Optional per-faction/per-type default minimap icons.
	•	Designer tooling or CI check to surface unknown types before runtime.
	•	Consolidate additional HUD safety checks (hearts/half-hearts) if needed.

⸻

API & JavaDoc References
	•	HeadsUpDisplayFactory
	•	MinimapComponent
	•	SpawnRegistry
	•	CollectablesConfig
(Browse via generated JavaDoc or source paths above.)

⸻

Related Tickets & PRs
	•	#217 Level/Puzzle Bug Fixes & Refactor
	•	#268 Minimap Refactor
	•	#188 Implement Level Config System & Level 3 Setup
	•	#270 Rework Collectables System
	•	PR: Hardening — Input/Minimap & Config Fail-Soft (PR #: TBD)

⸻

Changelog (short)
	•	Input: add null-safety to action checks.
	•	Minimap: default icon + clamp scale/alpha.
	•	Spawner: fail-soft unknown types/subtypes with warning.
	•	Tests & docs added/updated.