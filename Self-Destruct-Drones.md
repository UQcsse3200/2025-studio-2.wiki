# Self-Desrtruction-System

The chase system lets an enemy drone pursue the player once the player enters the light cone of detection.
It consists of two key parts:

###  ConeDetectorComponent: 
Detects when the player is inside or outside the light cone

### ChaseTask: 
Makes the entity move toward the player while adjusting speed and position

Together they give enemies reusable chase behaviour that can be combined with other tasks like patrol and cooldown.

# ConeDetectorComponent
## Design

This component checks whether the player enters or exits the cone of light projected by the drone.
Provides functionality to:

Detect player presence in the light cone

Trigger chaseStart when the player is detected

Trigger chaseEnd when the player leaves the cone or moves out of range

## Expected Behaviour

Adding this component to an entity means it can be given chase behaviour by AI tasks

Without it, ChaseTask cannot run

Handles detection logic separately from movement

## Example Usage
```
enemy.addComponent(new ConeDetectorComponent(player));
```

# ChaseTask
## Design

ChaseTask is an AI task that makes the drone move toward the player once detected.
It uses internal movement logic and configurable parameters to control:

### viewDistance: 
How far the drone can see

### maxChaseDistance: 
Maximum distance before chase ends

### hoverHeight: 
Vertical offset to maintain above the player

### dropRange: 
Trigger range for attack behaviours like bomb dropping

Requires ConeDetectorComponent to be attached to the entity.

## Expected Behaviour

Enemy switches from patrol to chase when the player enters the light cone

## While chasing:

Drone moves faster (speed increases during chase)

Maintains position above or close to the player

## Chase ends when:

* Player leaves the light cone

* Player exceeds the max chase distance

* Player is at a minimum safe distance

* When chase ends, chaseEnd is fired → cooldown starts → patrol resumes

### Example Usage
```

AITaskComponent ai = new AITaskComponent()
    .addTask(new PatrolTask(route, 1.5f)) // Patrol route
    .addTask(new ChaseTask(player, 10, 3f, 4f)); // Chase with distances
enemy.addComponent(ai);
```
```
drone.getComponent(PhysicsMovementComponent.class).setMaxSpeed(1.4f); // Faster movement
```
Expected Full Behaviour

* Patrol → Enemy follows waypoints (PatrolTask)

* Chase → Player enters light cone, ChaseTask activates, speed increases

* Cooldown → After chase ends, enemy waits before patrolling again

* Return to Patrol → Enemy resumes patrol until next detection