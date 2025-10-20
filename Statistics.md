# Overview
The statistics page aims to deliver useful, interesting and fun information for the player to view after each session. This feature is heavily inspired by the many games that come before this one that also implement a similar stats tracking feature. The stats that will be recorded are: total playtime (mins), upgrades collected, levelsCompleted, death count and achievements unlocked. More stats to track may be added in the future.

Stats are tracked statically across the whole game and are kept in the `StatsTracker` class. When certain stats need to be updated, the static functions in the `StatsTracker` class are called in other classes to alter stats.

## How to Access
To view the statistics page, simply click the 'stats' button on the main menu of the game.

<img width="676" height="381" alt="image" src="https://github.com/user-attachments/assets/63f62d7b-3063-4631-940e-97f6e6e7a22c" />

Afterwards, the page will appear and look like so:

<img width="678" height="380" alt="image" src="https://github.com/user-attachments/assets/6ba83729-e203-4353-a2c1-52b071cc7753" />

## Total Playtime
This stat tracks how long the player has spent in game. This excludes time spent in menus  and is strictly when the player is in a level playing the game. The stats page tracks it as minutes and updates every time a session ends. The following snippet belongs to the `StatsTracker` class.
```
public static long getPlaytimeMinutes() {
        long total = playtime;
        if (sessionStartTime > 0) {
            total += (System.currentTimeMillis() - sessionStartTime);
        }
        return total / 60000; // ms to minutes
    }
```

## Upgrades Collected
This stat tracks how many upgrades the player has collected in total. This triggers upon the player colliding with an upgrade component and the player acquiring it. The following snippet belongs to the `UpgradesComponent` class.
```
public boolean onCollect(Entity player) {
        if (player == null) return false;

        InventoryComponent inventory = player.getComponent(InventoryComponent.class);
        if (inventory != null) {
            if (!inventory.hasItem(InventoryComponent.Bag.UPGRADES, upgradeId)) {
                inventory.addItem(InventoryComponent.Bag.UPGRADES, upgradeId);
                StatsTracker.addUpgrade();
            }
            return true;
        }

        return false;
    }
```

## LevelsCompleted
This stat tracks how many levels the player has completed. This triggers upon the player walking through the door at the end of a gameplay level and does not count cutscenes. The following snippet belongs to the `MainGameScreen` class.
```
private void switchAreaRunnable(Areas area, Entity player) {
    if (area == null) return;

    GameArea oldArea = gameArea;
    oldArea.dispose();
    oldArea = null;

    System.out.println("Area switched to " + area);

    GameArea newArea = getGameArea(area);
    Areas newLevel = getNextArea(area);

    if (newArea != null) {
      StatsTracker.completeLevel();

```

## Death Counter
This stat tracks how many times the player dies, this includes the player dying to enemies, traps and the environment. This triggers upon the player reaching 0 health when their previous health was >= 0. The following snippet belongs to the `CombatStatsComponent` class.
```
public void setHealth(int health) {
    int oldHealth = this.health;
    if (health >= 0) {
      this.health = health;
    } else {
      this.health = 0;
    }
    if (entity != null) {
      entity.getEvents().trigger("updateHealth", this.health);
      // Trigger death event when health reaches 0 for the first time
      if (oldHealth > 0 && this.health == 0) {
        entity.getEvents().trigger("playerDied");
        StatsTracker.addDeath();
      }
    }
  }
```

## Achievements Unlocked
This stat tracks how many achievements the player has unlocked. An update to this counter is triggered when the player unlocks an achievement. The following snippet belongs to the `AchievementService` class.
```
private void unlock(AchievementId id, String title, String description) {
        unlocked.put(id, true);
        save(); // persist immediately
        for (Listener l : listeners) {
            l.onUnlocked(id, title, description);
        }
        StatsTracker.unlockAchievement();
    }
```

## Jump Counter
This stat tracks how many times the player has jumped throughout all sessions. This counter is only updated when the player actually moves upwards and is not tied to a key press (i.e. can't mash jump for extra jumps). The following code snippet belongs to the `PlayerActions` class.
```
public void jump() {
    if (isJumping && isDoubleJump) return;
    if(isJumping) isDoubleJump = true;
    Body body = physicsComponent.getBody();
    Vector2 vel = body.getLinearVelocity();

    if (vel.y != 0) {
      body.setLinearVelocity(vel.x, 0f);
    }
      float impulseY = body.getMass() * JUMP_IMPULSE_FACTOR;
      body.applyLinearImpulse(new Vector2(0f, impulseY), body.getWorldCenter(), true);
      StatsTracker.addJump();
      isJumping = true;
  }
```

## Codex Entries Read
Throughout the game, the player can interact with codex entries which will mark them as read. The tracker for this stat updates as soon as the player interacts with a codex terminal. The following code snippet belongs to the `CodexTerminalComponent` class.
```
private void onPlayerInteract() {

        // Should the player be in range...
        if (dx < 0.8f && dy < 0.8f) {
            // Update the texture of the terminal
            entity.getComponent(TextureRenderComponent.class).setTexture("images/terminal_off.png");

            // Disable light component
            entity.getComponent(ConeLightComponent.class).dispose();
            // Disable tooltip component
            entity.getComponent(TooltipSystem.TooltipComponent.class).dispose();

            // Set the codex entry to be unlocked
            codexEntry.setUnlocked();

            // Prevent player from interacting after first interaction
            interactedWith = true;
            StatsTracker.addCodex();
        }
    }
```


## Loading and Saving
Stats are tracked through saving and loading and thus will preserve even when the game is quit. Every time a stat is updated, it is also promptly saved to a JSON file. When the game is opened, the program checks for a `stats.json` and reads its values and uploads them to the stat tracker. If the `stats.json` file does not exist when saving, the program will make a new one with all fields set to 0.

### Saving Logic
```
public static void saveStats() {
        StatsData data = new StatsData();
        data.playtime = playtime;
        data.upgradesCollected = upgradesCollected;
        data.levelsCompleted = levelsCompleted;
        data.deathCount = deathCount;
        data.achievementsUnlocked = achievementsUnlocked;

        FileLoader.writeClass(data, FILE_PATH, FileLoader.Location.LOCAL);
    }
```

### Loading Logic
```
public static void loadStats() {
        StatsData data = FileLoader.readClass(StatsData.class, FILE_PATH,
                FileLoader.Location.LOCAL);
        if (data != null) {
            playtime = data.playtime;
            upgradesCollected = data.upgradesCollected;
            levelsCompleted = data.levelsCompleted;
            deathCount = data.deathCount;
            achievementsUnlocked = data.achievementsUnlocked;
        } else {
            playtime = 0;
            upgradesCollected = 0;
            levelsCompleted = 0;
            deathCount = 0;
            achievementsUnlocked = 0;
        }
    }
```

## Resetting Stats Page
The user is given the ability to reset all their stats back to the default if they would like. This can be done by pressing the reset button the bottom right of the statistics page.

## StatsTracker UML Diagram
<img width="682" height="502" alt="image" src="https://github.com/user-attachments/assets/544817d9-29ec-4033-8206-7543688b4f0f" />

## StatisticsScreen UML Diagram
<img width="899" height="567" alt="image" src="https://github.com/user-attachments/assets/e7a2c2b8-f6df-431d-9a5a-063ec9a6c066" />
