# Statistics Test Plan
To fully test the StatsTracker class, relevant methods of the class need to be tested. Some fields are difficult to test using JUnit (primarily playtime, visual aspects regarding UI and loading/saving) and will have to be tested physically instead such as running and game and checking if the appropriate action occurred.

## StatsTracker Class
Statistics handling in the game is done through the coordination of many classes, these include:
StatisticsScreen Class - the statistics page
StatisticsActions Class - the actions that can be taken inside the statistics page
StatsData - a wrapper class for StatsTracker
StatisticsDisplay - the UI component in the statistics page
StatsTracker - the logic behind updating, loading and saving statistics

Here, most of the visual components can be verified by running the game and thus JUnit tests to make sure the stats page is opening or if the UI is correct would be unnecessary and overly complex. The most important aspects to test are the logic of statistics handling and therefore methods in the StatsTracker class are most important to test.

### Total Playtime Testing

`getPlaytimeMinutes`

JUnit tests for playtime are difficult to write for testing suites since running a timer or timed entity in the background will slow down the entire testing suite. Instead playtime will be tested physicall and visually by playing and game and ensuring the playtime is being updated appropriately.

### StatsTracker Tests

`startSession`

This method triggers the start of a game session and is used for total playtime calculation. This field is difficult to test with JUnit so refer to total playtime testing.

`endSession`

This method triggers the end of a game session and is used for total playtime calculation. This field is difficult to test with JUnit so refer to total playtime testing.

`resetSession`

This method causes all fields to be reset to 0 and is called upon initialising a new StatsTracker class. This method is tested in the unit test `testResetSessionClearsStats` and checks if all fields have been initialised to 0 after the `resetSession` method is called.

`addUpgrade`

This method is tested in the unit test `testOnCollectIncrementsUpgrades` where a mock play entity, provided with a mock inventory component, is given an arbitrary upgrade component to collect. Here, check for if the component was collected and if the stats field for upgradesCollected has been updated by 1. Additionally, a check is made for if the upgrade is in the bag.

`completeLevel`

This method tested in the unit test `testCompleteLevl` starts by ensuring no levels have been completed on set-up. Then as the game switches through game areas, the number of levels completed should only increase after a level has been completed and NOT a cutscene.

`addDeath`

This method tested in the unit test `testAddDeathIncrementsCorrectly` where a mock player entity is provided with a mock `CombatStatsComponent`. When the player's health is set to 0 (dies) for the first time, the death counter is checked to increment to 1. Then the player's health is healed to 50 and set to 0 again. This should cause the death counter to increment to 2.

`unlockAchievement`

This method tested in the unit test `testUnlockedAchievements` where an AchievementService object and AchievementListener are mocked to assist with testing. First, call level started and then level completed on level 1. Then check if the `LEVEL_1_COMPLETE` and `STAMINA_MASTER` achievements have been unlocked since the previous calls mock level 1 being completed. The `STAMINA_MASTER` achievement involving completing level 1 without depleting the stamina bar should be unlocked as well since stamina was never mocked to be depleted. Then finally check if the achievements unlocked counter is at 2.

`addJump`

This method is tested in the unit test `testJumpCounter` where the `addJump` method is called five times. Before these calls, verify that the `jumpCount` is 0 and afterwards 5. This is quite a rudimentary test, but further verification needed can be achieved by playing the game and viewing the stats page.

`addCodex`

This method is tested in the unit test `testCodexReads` where the `addCodex` method is called five times. Before these calls, verify that the `codexReads` is 0 and afterwards 5. This is quite a rudimentary test, but further verification needed can be achieved by playing the game and viewing the stats page.

### Loading and Saving Testing

`saveStats` and `loadStats`

Loading and Saving preserves data across sessions and thus will preserve data between tests. This makes testing difficult and loading/saving functionality will be tested physically by playing the game, closing it and verifying if the appropriate fields have been updated.

### Reset Stats Testing

`resetStatsFile`

This functionality is very easily tested just by using it. By first preloading in some arbitrary stats and verifying that they're there, just hit the reset button and check if all fields have been reset to 0.