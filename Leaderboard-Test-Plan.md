# Leaderboard Test Plan
This document outlines the test plan for the LeaderboardComponent.
The purpose is to verify the correctness of functionality including: reading from, writing to, and updating a leaderboard data file.

# Leaderboard Display
The leaderboard display was manually verified to be working through numerous tests. It consists of the LeaderboardDisplay, LeaderboardActions and LeaderboardScreen. LeaderboardScreen instantiates LeaderboardDisplay and LeaderboardActions which respectively create the screen which displays the times of each player and enable the exit button functionality

## To be tested
- **Data Reading**: Correctly parsing of leaderboard data.
- **Data Writing**: Correctly parsing of leaderboard data.
- **Data Update Logic**:
	- Updating an existing player's score if the new score is better (lower).
	- Ignoring an update if the new score is worse (higher).
	- Forcing an update regardless of the new score.

## Tests
- **`testWriteData()`**: Verifies parsing of leaderboard data.
- **`testReadData()`**: Verifies parsing of leaderboard data.
- **`testHashMapSize()`**: Verifies that the number of leaderboard entries read matches the number written.
- **`testTimeSaves()`**: Verifies that a new score correctly overwrites an existing score for a player if it is better (lower time).
- **`testTimeTooBig()`**: Verifies that a worse score (higher time) does not overwrite a better score.
- **`testTimeSavesByForce()`**: Verifies that the `force` parameter correctly overwrites an existing score.
