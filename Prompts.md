# Prompt System

The prompts uses the tooltip to 'prompt' the user with certain text

## Overview

Main Implementation is in the PromptComponent().
The PromptComponent makes it so that when the player collides with its (non-solid) hitbox, it triggers a tooltip with a message, visible for a duration, both of which are passed through to it when created.

Example of usage in the JSON config for level 1: \
`{"type": "prompt", "x": 6, "y": 15, "speed": 5,  "dx":  2, "dy": 90, "extra": "Hit \"o\" to have a look at your objectives!"},`

Creates a hit box at (6,15) with dimensions (2,90) that when entered, triggers a tooltip with the message "Hit "o" to have a look at your objectives!" for 5 seconds