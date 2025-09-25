# Overview

## Player stats

Both the player and all entities that can damage it contain a `CombatStatsComponent`, which stores the following:

| Variable type | Variable name | Description |
| ------------- | ------------- | ----------- |
| `int`           | `health`        | The amount of health the entity has |
| `int`           | `baseAttack`    | The amount of damage the entity deals |
| `static final long` | `INVULN_FRAMES` | How many frames must pass before getting hit again |
| `long` | `lastHitFrame` | Last frame the entity was hit|
| `Entity` | `lastAttacker` | A reference to the last entity that dealt damage |


## Taking damage

`CombatStatsComponent` also implements the method `hit()`, which is how the player takes damage. The player can only take damage if enough frames have passed since the player last got hit. The method stores the attacking entity as the `lastAttacker` if damage is done. This is then used by the [Death Screen](../Death-Screen) to display a relevant message:

```
  public void hit(CombatStatsComponent attacker) {
    long currentFrame = Gdx.graphics.getFrameId();
    if (currentFrame - lastHitFrame > INVULN_FRAMES) {
      setLastAttacker(attacker.entity);
      lastHitFrame = currentFrame;
      int newHealth = getHealth() - attacker.getBaseAttack();
      setHealth(newHealth);

      // Animate hurt
      entity.getEvents().trigger("hurt");
    }
  }
```

The player takes damage through other entities' `CombatStatsComponent` invoking this method. Traps in particular also have a separate call to the player entity in order to move the player to a safe spot, as otherwise the player might not be able to get out of a specific trap.

Every time the player entity gets updated, `CombatStatsComponent` method `.isDead()` is called. If the player is indeed dead, then the [level reset](https://github.com/UQcsse3200/2025-studio-2/wiki/Level-Reset) is triggered.

Notably, both moving the player and resetting the level are done through the player entity once all of its components have been updated, as modifying other entities during the update causes a crash.

## Player UML diagram

<img width="943" height="873" alt="image" src="https://github.com/user-attachments/assets/ddbd26c0-bcf3-491b-9828-193ae9754794" />