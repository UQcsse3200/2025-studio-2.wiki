## Overview 

A player **Objective** is a specific type of `CollectableComponent` that is picked up by the player and is stored in the player's [`Inventory`](Inventory). Specifically, it is stored inside the Inventory Objectives `bag`. See [`Collectables`](Collectables) for the general pickup framework.  Objectives are created in the [`CollectableFactory`](Collectables). Objectives are textures stored in `assets/images/objectives` and are switched out for different, 'completed' textures once the player completes one.

## Implementation 

**Structure** 

* `ObjectivesComponent`: Adds collected objective to player's objective `bag` and logs objective collection based on the given `objectiveId`
* `ObjectivesTab`: Stores the textures for each objective based on their respective `objectiveId`
* `CollectableFactory`: Creates the objective entity with the necessary components.
* `CollectableComponent` & `ObjectContactListener`: handle pickup flow (see [`Collectables`](Collectables)).

Creation of objectives is completed in `CollectableFactory` as shown below:

```java
    public static Entity createObjective(String objectiveId, float width, float height) {
        Entity obj = new Entity()
                .addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
                .addComponent(new ColliderComponent()
                        .setLayer(PhysicsLayer.COLLECTABLE)
                        .setSensor(true)) // not blocking, overlap only
                .addComponent(new ObjectivesComponent(objectiveId));

        obj.setScale(width, height);
        PhysicsUtils.setScaledCollider(obj, width, height);

        return obj;
    }
```

### Expected Behaviour 

1. The objective is spawned at the same location of the player spawn using the appropriate method in `CollectableFactory`.
2. Standard pick up occurs (see [`Collectables`](Collectables)).
3. On success, `ObjectivesComponent.onCollect` is called and the objective is added to the player's inventory OBJECTIVES bag 
4. The player can then see their list of objectives in the objectives tab of the inventory
5. Once the player completes the objective, the correct objective texture is removed from their OBJECTIVES bag and is replaced with a 'completed' texture (e.g. `keycard_completed.png`)

### Usage Example

**Spawn Objective**

Creates a `Find the keycard` objective;

```java
    spawnEntityAt(CollectableFactory.createObjective("keycard", 2.0f, 2.0f), new GridPoint2(1, 3), true, true);
```