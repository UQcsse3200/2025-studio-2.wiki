## Overview 

A player **Upgrade** is a specific type of `CollectableComponent` that is picked up by the player and is stored in the player's [`Inventory`](Inventory). Specifically, it is stored inside the Inventory Upgrades `bag`. See [`Collectables`](Collectables) for the general pickup framework. Player upgrades unlock [`Advanced Player Movement`](https://github.com/UQcsse3200/2025-studio-2/wiki/Advanced-Movement). Upgrades are created in the [`CollectableFactory`](Collectables)

## Implementation 

**Structure** 

* `UpgradesComponent`: Stores the `upgradeId` string and handles adding specific upgrade to the correct inventory.
* `Collectablefactory`: creates the upgrade entity with the necessary components and texture.
* `CollectableComponent` & `ObjectContactListener`: handle pickup flow (see [`Collectables`](Collectables)).

**Creating The Upgrade Entities**

Each upgrade is created with its own specific collectable factory method. There are three create upgrade methods: 
* createDashUpgrade
* createGlideUpgrade
* createJetpackUpgrade

In each, the same composition of components is used. 

```java
Entity "UPGRADE NAME" = new Entity()
                .addComponent(new PhysicsComponent().setBodyType(BodyDef.BodyType.StaticBody))
                .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE).setSensor(true))
                .addComponent(new TextureRenderComponent("images/"UPGRADE NAME"_powerup.png"))
                .addComponent(new UpgradesComponent(""UPGRADE NAME""));

        "UPGRADE NAME".setScale(0.5f, 0.5f);
        PhysicsUtils.setScaledCollider("UPGRADE NAME", 0.5f, 0.5f);

        return "UPGRADE NAME"
```

### Expected Behaviour 

1. The upgrade is spawned using the appropriate method in `CollectableFactory`.
2. Standard pick up occurs (see [`Collectables`](Collectables)).
3. On success, `UpgradesComponent.onCollect` is called and the upgrade is added to the players inventory UPGRADES bag 
4. The player is now able to access the feature the upgrade unlocks (see [`Advanced Movement`](https://github.com/UQcsse3200/2025-studio-2/wiki/Advanced-Movement)

### Usage Example

**Spawn Upgrade**

Follows the Dash upgrade for this example. 

```java
    Entity upgrade = CollectableFactory.createDashUpgrade();
    spawnEntityAt(upgrade, new GridPoint2(posx, posy), true, true);
```

### UML DIAGRAM

<img width="608" height="536" alt="image" src="https://github.com/user-attachments/assets/e29cc208-0e05-48fa-ac49-c15cd6daaa11" />

