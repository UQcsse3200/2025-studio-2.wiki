This page documents all custom sound effects added to the game, including where each is implemented and a brief description of what event triggers them. These sound effects enhance player feedback and immersion across various gameplay systems such as movement, interaction, and UI.

The volume of all sound effects can changed using the master volume slider on either the home settings page or the in game settings screen.


## Thud Sound

**File:** core/assets/sounds/thudsound.mp3

**Triggered When:** The player collides with the ground or a hard surface after jumping.

**Implemented In:** PlayerActions


## Door Open Sound

**File:** core/assets/sounds/doorsound.mp3

**Triggered When:** A locked door successfully unlocks and opens.

**Implemented In:** DoorComponent


## Jetpack Sound

**File:** core/assets/sounds/jetpacksound.mp3

**Triggered When:** Player activates and uses the jetpack upgrade.

**Implemented In:** PlayerActions


## Walking Sound

**File:** core/assets/sounds/walksound.mp3

**Triggered When:** Player walks left or right on foot along a platform.

**Implemented In:** PlayerActions


## Dash Sound

**File:** core/assets/sounds/dashsound.mp3

**Triggered When:** Player performs a dash action.

**Implemented In:** PlayerActions


## Death Sound

**File:** core/assets/sounds/deathsound.mp3

**Triggered When:** Player health reaches zero and they die.

**Implemented In:** DeathScreenDisplay


## Damage Sound

**File:** core/assets/sounds/damagesound.mp3

**Triggered When:** Player takes damage but survives.

**Implemented In:** PlayerAnimationController


## Button Click Sound

**File:** core/assets/sounds/buttonsound.mp3

**Triggered When:** Player clicks a button in any UI screen

**Implemented In:** DeathScreenDisplay, MainMenuDisplay, SettingsMenuDisplay, CutsceneDisplay, SettingsTab, PauseMenuDisplay


## Interact/Pickup Sound

**File:** core/assets/sounds/pickupsound.mp3

**Triggered When:** Player interacts with or collects an item.

**Implemented In:** PlayerActions


## Ladder Extending Sound

**File:** core/assets/sounds/laddersound.mp3

**Triggered When:** Player deploys a ladder to extend it.

**Implemented In:** LevelOneGameArea
