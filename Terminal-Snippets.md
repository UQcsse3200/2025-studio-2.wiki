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
