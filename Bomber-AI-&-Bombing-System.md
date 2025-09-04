# Overview
This page provides an overview of the bomb attacks performed by Bomber Drone entities.

**Implementation (High-Level)**
* `BombChaseTask`: Task that moves the entity above a target, then handover to `BombDropTask` when in the drop zone
* `BombDropTask`: Task that makes an entity drop bombs. Calls `ProjectileFactory.createBomb()`
* `BombComponent`: Handle countdown, land detection, damage and knockdown. Spawn explosion VFX
* `ExplosionAnimationController`: Play an explosion animation exactly once before disposing

For more detail on how `ProjectileFactory`, `BombComponent` and `ExplosionFactory` interact, see [[Projectiles & Explosions | Projectiles & Explosions]]. 

This page will focus on the core AI tasks behind bomb attacks: `BombChaseTask` and `BombDropTask.`.

# **BombChaseTask:**
Makes the entity move toward the player while adjusting speed and position. Hover at a certain distance above the target, preparing for the bomb attack.

Together they give enemies reusable chase behaviour that can be combined with other tasks like patrol and cooldown.

## **Design**
BombChaseTask is constructed upon the Enemy Chase System. It employs the underlying logic of the base chasing system, augmenting it with behavioural logic better suited to enemies whose primary attack method involves large-scale explosions.  
Once positioned above the target, it maximises confinement within its attack range while simultaneously maintaining a specific distance. This distance is determined by both the explosion radius and the enemy's own movement speed.

The following configurable parameters will be used to control this task:

**target:**            
the entity to chase

**priority:**          
task priority when chasing

**viewDistance:**      
maximum distance at which chasing can start (when inactive)

**maxChaseDistance:**  
maximum distance before chasing stops

**hoverHeight:**       
preferred vertical offset to maintain above the target

**dropRange:**         
horizontal range within which the target is considered in the bomb-drop zone

**minHeight:**         
minimum vertical difference (drone above target) to qualify for the drop zone


## **Expected Behaviour**
Adding this component to a drone entity means it can be given chase behaviour by AI tasks and certain control

Without it, the enemy bomber can not attack accurately

## **Example Usage**

`AITaskComponent aiComponent = drone.getComponent(AITaskComponent.class);
 BombChaseTask chaseTask = new BombChaseTask(target, priority, viewDistance, maxChaseDistance, hoverHeight, dropRange, minHeight);
 aiComponent.addTask(chaseTask)`




Patrol → Enemy follows waypoints (PatrolTask)

Chase → Player enters light cone, ChaseTask activates, speed increases

Cooldown → After chase ends, enemy waits before patrolling again

Return to Patrol → Enemy resumes patrol until next detection