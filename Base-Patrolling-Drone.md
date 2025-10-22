# Overview
The Base Patrolling Drone extends the baseline Drone with waypoint-based movement. The default behaviour is traversal of a predefined route, until activation makes it chase the player. When the chase ends, it cools down briefly, then spawns back to the route and resumes patrol. 

Related:  [[Enemy Activation System | Enemy Activation System]]

## Implementation

The patroller is created with `EnemyFactory.createPatrollingDrone()` and requires a predefined route. Internally it builds a standard drone first, with the spawn position set as the first waypoint of the patrol. 


<img width="659" height="219" alt="Screenshot 2025-10-09 at 4 33 03 am" src="https://github.com/user-attachments/assets/e96d54c0-cd72-4a5d-a6c0-a42f0504156a" />


Compared to the base drone, the patroller adds two thiings:
* A `PatrolRouteComponent` containing the ordered list of waypoints
* A `PatrolTask` configured with a 1s wait at each waypoint

**AI Task and Priorities**

The patroller keeps the base drone `ChaseTask` and `CooldownTask`, adding `PatrolTask` as a lower priority background behaviour. During gameplay, the `PatrolTask` is the default AI behaviour until the activation system fires `enemyActivated`. The `ChaseTask` pre-empts patrol immediately, causing the patroller to pursue the target. When chase yields (player escapes) `CooldownTask` runs its short recovery, after which `PatrolTask` is scheduled.

Related:  [[Chase | Enemy Chase Behaviour]], [[Cooldown | Enemy Cooldown Behaviour]], [[Patrol | Enemy Patrol Behaviour]]

## Expected Behaviour

Behaviour Loop: Patrol -> Activation -> Chase -> Cooldown -> Teleport -> Resume Patrol

Chase pre-empts cooldown if the enemy is activated before the task finishes.

## Design

Drone animations reflect the current AI behaviour.

| Patrol | Idle | Chase | Teleport |
| --- | ---- | ---- | ----|
| ![chase_scan](https://github.com/user-attachments/assets/39cd4cc5-76e6-4221-8c94-0566f426922d) | ![idle](https://github.com/user-attachments/assets/3f704bcb-68ca-436d-9c42-57eb4028b8f0) | (Insert) | (Insert) |

## Example Usage
```
// In game area
public void spawnPatrollingDrone() {
    Vector2 p(int x, int y) return terrain.tileToWorldPosition(new GridPoint2(x, y));
    Vector2[] route = { p(4, 11), p(8, 11), p(8, 13), p(4, 13) };

    Entity drone = EnemyFactory.createPatrollingDrone(player, route);
    drone.addComponent(new ActivationComponent("securityCamId");

    spawnEntityAt(drone, new GridPoint2(4, 11), true, true);
}
```
## Sequence Diagram: Base Patrolling Drone Assembly and Creation
<img width="932" height="944" alt="PatrollingDroneSequence" src="https://github.com/user-attachments/assets/9be90094-775b-446f-a52d-5588161fb206" />

