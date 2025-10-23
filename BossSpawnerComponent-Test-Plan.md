Test plan:
## createsWithTriggers_andFindsPlayer

Constructor + create() is normal and does not throw exceptions

The number of triggers is saved

Players can now be found correctly via the PlayerActions component (getPlayer()!=null)

## doesNotActivateTriggerBeforePositionReached

When the player's X coordinate has not reached the trigger point, the trigger should not be marked and no phase start event should be sent.

## activatesTriggerAndStartsPhase_whenPlayerReachesX

When the player's X coordinate reaches/exceeds the trigger value

The corresponding trigger is marked as triggered;

Sends spawningPhaseStart and boss:phaseChanged events (at least once).

## resetTriggers_allowsRetriggeringPhase

After triggering once, call resetTriggers():

The trigger state is reset and the index is returned to zero;

Crossing the trigger point again can start the phase again (total number of event triggers ≥ 2).

## addsNewTriggerDynamically

When a new trigger is added at runtime, getTriggerCount() will increase.

## handlesEmptyEntityService_gracefully

If there are no entities in the world (no player found), create()/update() is still safe;

getPlayer() is null is acceptable.

## handlesEmptyTriggerList

Even if an empty trigger list is passed in, the component will run safely, and the number of triggers will be 0.
duringInitialCooldown_noDroneCreated_withoutAssets

Initial cooldown at the start of the simulation: In the second frame, spawnCooldown is deducted to ≤0 and the system returns early.

The third frame will not enter the windup branch and trigger "generateDroneStart";

## duringInitialCooldown_noDroneCreated_withoutAssets
Setup spawnCooldown = 0.5
deduct all the cooldown at once, but return early in the if(spawnCooldown>0) branch
At least one pre-swing animation event has been triggered
