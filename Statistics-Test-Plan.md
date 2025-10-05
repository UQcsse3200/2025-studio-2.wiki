# Statistics Test Plan
To fully test the StatsTracker class, relevant methods of the class need to be tested. Some fields are difficult to test using JUnit (primarily playtime and visual aspects regarding UI) and will have to be tested physically instead such as running and game and checking if the appropriate action occurred.

## StatsTracker Class
Statistics handling in the game is done through the coordination of many classes, these include:
StatisticsScreen Class - the statistics page
StatisticsActions Class - the actions that can be taken inside the statistics page
StatsData - a wrapper class for StatsTracker
StatisticsDisplay - the UI component in the statistics page
StatsTracker - the logic behind updating, loading and saving statistics

Here, most of the visual components can be verified by running the game and thus JUnit tests to make sure the stats page is opening or if the UI is correct would be unnecessary and overly complex. The most important aspects to test are the logic of statistics handling and therefore methods in the StatsTracker class are most important to test.

### Total Playtime Testing
JUnit tests for playtime are difficult to write for testing suites since running a timer or timed entity in the background will slow down the entire testing suite. Instead playtime will be tested physicall and visually by playing and game and ensuring the playtime is being updated appropriately.

### StatsTracker Tests

`startSession`

This method triggers the start of a game session and is used for total playtime calculation. This field is difficult to test with JUnit so refer to total playtime testing.

