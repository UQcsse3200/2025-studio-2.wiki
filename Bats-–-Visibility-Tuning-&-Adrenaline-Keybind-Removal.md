Bats – Visibility Tuning & Adrenaline Keybind Removal

Overview

This change improves the in-game visibility of bats in darker caves and removes the player “Adrenaline” keybind so the effect can’t be triggered by input.
Gameplay balance (damage, knockback, speed, patrol routes) is unchanged.
	•	Visibility: bats rendered from images/flying_bat.atlas are scaled up slightly so they read clearly against the cave background.
	•	Adrenaline input: the keyboard binding is unassigned/ignored so players can’t activate the effect via a key press.

⸻

Files Touched

(Paths relative to source/core/src/main/com/csse3200/game/)

	•	Bats / Rendering
	•	entities/factories/BoxFactory.java
– AutonomousBoxBuilder.build() applies a small, bat-only visual scale multiplier when texturePath is a bat atlas (flying_bat.atlas). No physics/damage changes.
	•	Input / Adrenaline
	•	components/player/KeyboardPlayerInputComponent.java (or your team’s input component)
– Unbind/ignore the adrenaline key. If your adrenaline trigger lives elsewhere (e.g., PlayerActionsComponent), guard it there as well.
	•	(Optional) Any “adrenaline” UI prompt strings or tooltips if present.

⸻

Design Decisions
	•	Why scale (not recolor)? A 25–35% scale increase improves silhouette recognition without introducing palette clashes or per-sprite recolor work. It’s a pure render tweak (no hitboxes changed).
	•	Why remove the keybind instead of the effect? Sprint scope was to stop manual triggering. Other systems that might reference adrenaline don’t need refactors yet.

⸻

Implementation Notes

Bat visibility (render-only)
	•	Inside AutonomousBoxBuilder.build() we detect bats by atlas name and apply a small visual scale multiplier once at the end of the builder.

// Pseudocode summary of what was added
boolean isBat = texturePath.endsWith(".atlas") && texturePath.contains("flying_bat");
float mul = isBat ? 1.3f : 1f;  // ~30% larger for readability
autonomousBox.setScale(scaleX * mul, scaleY * mul);

	•	No change to:
	•	physics body type (still kinematic for bats),
	•	collider/Hitbox,
	•	CombatStatsComponent damage,
	•	TouchAttackComponent knockback.

If a future tint is desired, it should be done via your animation/renderer API (only if supported), but it’s not required here.

Adrenaline keybind removal
	•	Unmap the adrenaline key in your input component (e.g., clear the binding or early-return in the handler).
	•	If there’s a method like onAdrenalineKey(), make it a no-op or keep behind a feature flag until fully removed.
	•	Ensure no UI prompts still instruct the player to press the adrenaline key.

⸻

Where It Shows Up (in game)

Bats are spawned via the existing bat room/platform code that uses images/flying_bat.atlas, for example:
	•	LevelOneGameArea.spawnPlatformBat()
	•	LevelOneGameArea.spawnLevelOneBatRoom()

Because the scale tweak is automatic for flying_bat.atlas, no area code changes are required to benefit from the visibility improvement.

⸻

How To Verify (Manual)
	1.	Run the game as usual.
	2.	Navigate to any area that spawns bats (e.g., Level 1 bat room).
	3.	Observe that bats are noticeably larger and easier to spot against the cave background.
	4.	Confirm player damage and knockback from bat contact behave exactly as before.
	5.	Try the old adrenaline key (document your team’s previous binding) — nothing should happen (no effect, no UI change).
	6.	Check logs for no new warnings.

⸻

Suggested Unit Tests (Optional, Fast)

If you add tests, place them under source/core/src/test/....

	•	BoxFactoryTest
	•	bats_shouldApplyVisibilityScale()
Build with texture("images/flying_bat.atlas") and assert entity.getScale() increased by the chosen multiplier.
	•	nonBat_shouldNotChangeScale()
Build with a non-bat texture and assert scale unchanged.
	•	bats_doNotChangeDamageOrKnockback()
Assert CombatStatsComponent and TouchAttackComponent values unchanged.
	•	KeyboardPlayerInputComponentTest (or equivalent)
	•	adrenalineKey_ignored()
Simulate the adrenaline key event and assert no player state/effect changes or events fired.

⸻

Risks & Mitigations
	•	Sprite overlap: the larger sprite may overlap tight spaces. Keep the multiplier modest (we used ~1.3×).
	•	Multiple bat atlases: If art renames the atlas, update the filename check to a more robust tag (config or enum).

⸻

Future Work (Nice-to-have)
	•	Add a configurable renderer tint for bats in the cave only (e.g., via area theme).
	•	Expose the scale multiplier via config so level designers can tweak per area.
	•	Fully remove adrenaline systems after confirming nothing else references it.

⸻

Changelog (fill after you push)
	•	Code: BoxFactory.java (commit: <insert link>)
	•	Code: KeyboardPlayerInputComponent.java (commit: <insert link>)
	•	Tests (optional): <insert links>
	•	Wiki page created: <this page link>

⸻

Contributors
	•	Rudra (Team 3 – Puzzles) – implementation & docs
	•	Team 3 reviewers – gameplay sanity check