`public HashMap<String, Long> readData()`

To be tested in: `public void testReadData()`. This will test whether the data is correctly read from the file after being written and that the data is equivalent to what was written. Also tested in `public void testHashMapSize()` which asserts that the correct amount of data was read.


`public void writeData(HashMap<String, Long> map)`

To be tested in: `public void testWriteData()`. Tests whether overwriting the existing data works correctly.


`public void updateLeaderboard(String name, long score, String filePath)`

To be tested in `public void testTimeSaves()`, `public void testTimeSavesByForce()`, `public void testTimeTooBig()`, `public void testTimeSaves()`. These test cases test edge cases and the core functionality of the leaderboard. That is times can be added, times can be added by force, times aren't added when the time taken was longer than the existing record for that player, times are added/overwritten as needed whether or not the player existed in the file beforehand.
