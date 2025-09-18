# Drone Death Collision with Trap/DeathZone

The DeathOnTrapComponent implements how drone enemies are destroyed when colliding with traps or death zones. Its primary purpose is to provide a visually clear destruction mechanic, including playing an explosion animation before safely removing the drone from the game world. 

## Overview

Event-driven: listens for `collisionStart `events with traps or death zones.

Animation: triggers a `bomb_effect `animation (0.05s per frame, `NORMAL `mode) before destruction.

Cleanup: after the animation finishes, the drone’s physics body is destroyed and the entity is unregistered from the `EntityService`.


This system extends gameplay by allowing drones to act as puzzle elements, for example, luring drones into traps to clear areas or create safe paths for the player. 

## Event Contract

On the drone entity:

Listens for:

* `collisionStart(Fixture me, Fixture other)`

* `reset()`

On `collisionStart`:

If other entity has a `TrapComponent `or `DeathZoneComponent `→ `triggerDeath`()

On reset:

Resets the `triggered `state

Re-enables the collider if the drone wasn’t disposed

## Core Behaviour

Trigger Conditions

Collision with an entity containing either:

* `TrapComponent`

* `DeathZoneComponent`

Trigger Sequence

1. Collider disabled → prevents further interactions.
2. Explosion animation started (`bomb_effect`).
3. A timer (`ANIMATION_DURATION` = 0.5f) schedules disposal.
4. On timer expiry:
* Drone unregistered from `EntityService`.
* Physics body destroyed 
* Entity disposed.

## Usage

Attach at spawn time in the Enemy Factory for drones:

`enemy.addComponent(new DeathOnTrapComponent());`


Ensure the AnimationRenderComponent includes the bomb_effect animation:

`animator.addAnimation("bomb_effect", 0.05f, Animation.PlayMode.NORMAL);`

## Behaviour Flow
1. Idle/Chase → normal drone behaviour
2. Collision with trap/death zone
* `collisionStart `event fired
* `triggerDeath()` called
3. Explosion animation plays (0.5s)
4. Entity cleanup → drone removed from world

Puzzle state updated → trap is now cleared