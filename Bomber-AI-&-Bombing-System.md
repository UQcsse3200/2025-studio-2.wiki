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
BombChaseTask is constructed upon the [Enemy Chase System](https://github.com/UQcsse3200/2025-studio-2/wiki/Enemy-Chase-System). It employs the underlying logic of the base chasing system, augmenting it with behavioural logic better suited to enemies whose primary attack method involves large-scale explosions.  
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



# **BombDropTask:**
Task that makes drone drop bombs when the target is in its attack zone.

Higher priority than chase when conditions are met.

## **Design**
Once the chasing process described above is complete and the Bomber drone has locked onto the target within its attack range, the drone will utilise the BombDropTask as its attack technique.

BombDropTask is a comprehensive behavioural chain developed based on target location determination, drone configuration transformation, bomb generation, and the implementation of explosive effects. The act of dropping serves as both a prerequisite and an essential condition for all subsequent attacks. Consequently, specific time resources are allocated to this task, where it assumes a critical role.

@param target player or other entity to attack
     * @param priority priority to task
     * @param dropRange max horizontal distance to consider "below"
     * @param minHeight min vertical different (drone above target) to allow bomb drops
     * @param cooldown min time between consecutive drops in seconds



The following configurable parameters will be used to control this task:

**target:**            
player or other entity to attack

**priority:**          
priority to task

**dropRange:**      
max horizontal distance to consider "attack range"

**minHeight:**  
min vertical difference (drone above target) to allow bomb drops

**cooldown:**       
min time between consecutive drops in seconds


## **Expected Behaviour**
After completing the chasing task and locking onto the target, the BombDropTask takes priority over current actions and determines the target's precise location. If the target is only at the edge and has a high probability of being unreachable, the BombDropTask will not trigger the bomb-dropping action. 

However, once the target enters a reasonable attack range, the Drop task will rapidly trigger and generate a bomb entity. The bomb entity detonates immediately upon contact with the target or an obstacle, creating an explosion zone with a controllable radius and damage. Both the bomb entity and explosion effects are disposed within a reasonable timeframe.

## **Example Usage**

`AITaskComponent aiComponent = drone.getComponent(AITaskComponent.class);

 BombDropTask dropTask = new BombDropTask(target, priority, dropRange, minHeight, cooldown);

 aiComponent.addTask(dropTask)`


# **Expected Full Behaviour**

Bomber Chase → Bomber finds the target and tries to get the best dropping position

Bomber Detect → Bomber finds the target in the attack area (light cone)

Bomber Drop → Bomber drops the bomb on the target

Bomb Generate → Bomb is generated and collides

Explosion Generate → Explosion is generated and disposed

Bomber Detect 
...