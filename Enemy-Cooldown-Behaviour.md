Enemy cooldown behaviour resets enemies cleanly after a chase. The `CooldownTask` idles for a short period, plays a teleport animation window, then snaps the enemy back to a defined reset point (patrol start or spawn). This avoids awkward beelining and keep encounters readable.

## Purpose
* Provides a post-chase reset that
    * Waits for a configurable cooldown duration 
    * Emits clean events for VFX/animations (`"cooldownStart"`, `"teleportStart"`, `"cooldownEnd"`)
    * Teleports the entity to a sensible reset position:
        1. First patrol waypoint (if present)
        2. Original spawn position, else
        3. Current position (fallback)
* Remains inactive unless explicitly activated so it never overrides default patrol or idle behaviour


## Expected Behaviour
1. Activate: When chase ends
2. CooldownStart: Enemy idles via `WaitTask(waitTime)`
3. Cooldown elapses: TeleportStart -> brief `WaitTask(1.0f)` for the teleport animation to play
4. Teleport to reset position -> CooldownEnd -> Task internally deactivates so it is stopped by AI task scheduler

## Public Methods
```
new CooldownTask(float waitTime)
new CooldownTask(float waitTime, String teleportEvent)
void activate()
void deactivate()
boolean isWaiting()
boolean isTeleporting()
```

**Priority:** Returns **5** when active and **-1** when deactivated.
This makes cooldown preempt lower-priority behaviours only when it is armed (e.g. `PatrolTask`)

## Basic Sequence Diagram for Cooldown

The following diagram provides a high level overview of the cooldown task. For a complete overview of enemy AI behaviour, see the sequence diagram in [[Activation | Enemy Activation System]].

<img width="778" height="1031" alt="cooldown" src="https://github.com/user-attachments/assets/519b1fa3-0f78-474e-a7d1-efd6cb926373" />
