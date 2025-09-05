# A collection of useful terminal examples These are not particularly well tested

- **This sets the player health to basically infinite**
  ```java
  p = getPlayer();  
  cs = p.getComponent(.com.csse3200.game.components.CombatStatsComponent);  
  cs.setHealth(.java.lang.Integer.MAX_VALUE);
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
  
  setGlobal("disableAI", () {
    forEachAI((droneEntity) {
      false = false;
      droneEntity.setEnabled(false);
    });
  });
  
  setGlobal("enableAI", () {
    forEachAI((droneEntity) {
      false = false;
      droneEntity.setEnabled(false);
    });
  });
  ```

