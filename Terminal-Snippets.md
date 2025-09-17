# A collection of useful terminal snippets.

>[!NOTE]
>These are not particularly well tested

- **This defines a function to set the player health to basically infinite**
  ```java
  setGlobal("god", () {
    p = getPlayer();  
    cs = p.getComponent(.com.csse3200.game.components.CombatStatsComponent);  
    cs.setHealth(.java.lang.Integer.MAX_VALUE);
  });
  god();
  ```

- **Add functions to enable / disable anything that has an AI component**
  eg: to disable drones type `disableAI();` in terminal after copy pasting this. Type `enableAI` to enable again.
  ```java
  setGlobal("forEachAI", (fn) {
    setGlobal(".fn", fn);
    forEach(getEntities(), (e) {
      setGlobal(".e", e);
      if(not(isNull(e.getComponent(.com.csse3200.game.ai.tasks.AITaskComponent))), () {
        fn = getGlobal(".fn");
        fn(getGlobal(".e"));
      });
    });
  });  
  
  setGlobal("stopAI", () {
    forEachAI((droneEntity) {
      false = false;
      droneEntity.setEnabled(false);
    });
  });
  
  setGlobal("startAI", () {
    forEachAI((droneEntity) {
      true = true;
      droneEntity.setEnabled(true);
    });
  });

  stopAI();
  ```

- **Turn off/on the gravity**
  `setGravity(0.0);` for 0 gravity, `setGravity(-40.0);` to restore gravity
  ```java
  setGlobal("setGravity", (gravity) {
    ps = physicsService();  
    ps.engine.world.setGravity(.com.badlogic.gdx.math.Vector2(0.0, gravity));
  });

  setGravity(-10.0);
  ```

- **Skip any game level(NOT cutscenes)**
  ```java
  game.screen.gameArea.trigger("doorEntered");
  ```
  This is not yet merged, see comment for **`Transition to any arbitrary game area`**

- **Transition to any arbitrary game area**

  ```java
  game.screen.switchArea(<area name>, getPlayer());
  ```

  eg:
  ```java
  game.screen.switchArea("sprint1", getPlayer());
  ```

  >game area names are present in `source/core/src/main/com/csse3200/game/screens/MainGameScreen.java:switchAreaRunnable`    

  This is not yet merged into main but you can apply the following patch as a temporary measure
  ```patch
  --- a/source/core/src/main/com/csse3200/game/GdxGame.java
  +++ b/source/core/src/main/com/csse3200/game/GdxGame.java
  @@ -8,6 +8,7 @@ import com.csse3200.game.input.Keymap;
   import com.csse3200.game.screens.MainGameScreen;
   import com.csse3200.game.screens.MainMenuScreen;
   import com.csse3200.game.screens.SettingsScreen;
  +import com.csse3200.game.ui.terminal.TerminalService;
   import org.slf4j.Logger;
   import org.slf4j.LoggerFactory;
   
  @@ -34,6 +35,8 @@ public class GdxGame extends Game {
       Gdx.gl.glClearColor(248f/255f, 249/255f, 178/255f, 1);
   
       setScreen(ScreenType.MAIN_MENU);
  +
  +    TerminalService.getShell().setGlobal("game", this);
     }
   
     /**
  @@ -63,6 +66,7 @@ public class GdxGame extends Game {
     public void dispose() {
       logger.debug("Disposing of current screen");
       getScreen().dispose();
  +    TerminalService.getShell().setGlobal("game", null);
     }
   
     /**
  ```

