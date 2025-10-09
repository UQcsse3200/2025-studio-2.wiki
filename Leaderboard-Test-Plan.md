# Leaderboard Test Plan
To fully test the Leaderboard class I examined the three main methods (and their overloads) and brainstormed both smoke tests and boundary tests which would cover the main and edge test cases. This included adding names and times to the leaderboard, reading and writing the data correctly. Ensuring that times weren't overwritten if they were slower, and other similar tests. These were also verified manually by inspecting both the leaderboard.json file and the in game Leaderboard display.

# Leaderboard Display
The leaderboard display was manually verified to be working through numerous tests. It consists of the LeaderboardDisplay, LeaderboardActions and LeaderboardScreen. LeaderboardScreen instantiates LeaderboardDisplay and LeaderboardActions which respectively create the screen which displays the times of each player and enable the exit button functionality

`public HashMap<String, Long> readData()`

To be tested in: `public void testReadData()`. This will test whether the data is correctly read from the file after being written and that the data is equivalent to what was written. Also tested in `public void testHashMapSize()` which asserts that the correct amount of data was read.
> yo


`public void writeData(HashMap<String, Long> map)`

To be tested in: `public void testWriteData()`. Tests whether overwriting the existing data works correctly.


`public void updateLeaderboard(String name, long score, String filePath)`

To be tested in `public void testTimeSaves()`, `public void testTimeSavesByForce()`, `public void testTimeTooBig()`, `public void testTimeSaves()`. These test cases test edge cases and the core functionality of the leaderboard. That is times can be added, times can be added by force, times aren't added when the time taken was longer than the existing record for that player, times are added/overwritten as needed whether or not the player existed in the file beforehand.
