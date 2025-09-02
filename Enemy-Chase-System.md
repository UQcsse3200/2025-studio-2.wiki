Expected Behaviour

Drone switches from Patrol → Chase when player enters the light cone (ConeDetectorComponent)

While chasing:

Speed is increased (setMaxSpeed(1.4f))

Drone follows player, maintaining hoverHeight above them

If already above player horizontally, it hovers in place above the target

Chase stops when:

Player leaves the light cone, or

Player exceeds maxChaseDistance, or

Drone reaches minimum safe threshold distance

On chase end:

Drone fires chaseEnd event

Cooldown task activates, then drone resumes patrol

EnemyFactory
Design

EnemyFactory builds drones with chase capability and ties together AI tasks and components.
Key methods:

createDrone(target, spawnPos): creates a drone that idles until chasing

createPatrollingDrone(target, route): patrols waypoints but can switch into chase

Each drone includes:

ChaseTask for pursuing player

CooldownTask to delay after chase

BombDropTask for offensive actions during chase

DroneAnimationController to update animations (float → angry_float)

Example Usage