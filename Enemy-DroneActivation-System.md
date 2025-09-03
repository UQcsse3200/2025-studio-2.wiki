# DroneActivation
## Design

The `DroneActivation` component manages the transition between passive and active states of a drone.

It provides:

* Player detection within a surveillance radius

* Optional environment-based activation (e.g., light/color change triggers)

* State transitions (Passive → Active → Cooldown)

## Expected Behaviour

By default, drones remain in Passive mode. 

When the player enters the detection range (or an environment trigger is fired), the drone activates. Upon activation, the drone can be assigned new tasks (e.g., chasing the player, firing a bomb).

When the player leaves range, the drone enters Cooldown, then resumes patrol/idle behaviour.

### Example Usage
```
DroneActivation activation = new DroneActivation(player, 12f, environmentLight);
enemy.addComponent(activation);
```
# DroneFactory
## Design

`DroneFactory` is responsible for creating and configuring drone entities with all the necessary components.

It defines:

  * The base drone entity

  * Attachment of core AI components (`DroneActivation`, `ChaseTask`, `PatrolTask`)

  * Movement settings such as speed, height, and physics properties

This centralises drone setup, ensuring consistency across levels.

## Expected Behaviour

Level designers can call `DroneFactory.create()` to generate a fully configured drone.

Each drone will already have `DroneActivation` attached, making it responsive to player detection or environment triggers.

Additional AI tasks (patrol, chase, attack) can be stacked on top of the default configuration.

### Example Usage
```
Entity drone = DroneFactory.create(player, route, environmentLight);
gameArea.spawnEntity(drone);
```
# LightComponent
## Design

`LightComponent` provides environment-triggered behaviour by monitoring the light state of a level.
It works in coordination with `DroneActivation` to act as an activation signal.

## Responsibilities

* Tracks light properties (e.g color, intensity, active state)

* Notifies listeners when changes occur

* Provides `isTriggered()` so other components can query activation status

## Expected Behaviour

* Initially holds a default light state

* When a scripted change occurs (e.g., alarm turns red) → triggers activation

* Other systems, like DroneActivation, check the light state each update

### Example Usage
```
LightComponent light = new LightComponent(defaultColor);
drone.addComponent(light);

// DroneActivation listens to light changes
drone.addComponent(new DroneActivation(player, 10f, light));
```
#Full Behaviour Flow

1. Patrol → Drone follows waypoints (configured via `DroneFactory`)

2. Activation → Triggered by either:

   * Player enters detection radius (`DroneActivation`)

   * `LightComponent` signals an environment change

3. Chase → Drone switches to pursuit logic (AI tasks)

4. Cooldown → On losing the player, the drone pauses before returning

5. Return to Patrol → Drone resumes original behaviour