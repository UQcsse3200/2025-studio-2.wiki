# Overview
The leaderboard page aims to spice up the game with some competition and interesting statistics about your time. This may increase replayability of the game as players aim to improve and beat their own and other's scores. It utilises the `LeaderboardComponent` to read, write, and update the `leaderboard.json` file.

## Usage
To interact with the leaderboard from anywhere in the code, first get the singleton instance. All operations are performed on this single object.

```java
// Get the singleton instance of the leaderboard
LeaderboardComponent leaderboard = LeaderboardComponent.getInstance();

// Example: Update a player's score after completing a level
long completionTime = 50000;
leaderboard.updateLeaderboard(getLevelName() + "PlayerName", completionTime);

// Example: display scores
Map<String, Long> scores = leaderboard.getData();
for (Map.Entry<String, Long> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

## How does the LeaderboardComponent work (Low Level)?
The `LeaderboardComponent` is implemented as a **singleton**, meaning there is only one instance of it throughout the application's lifecycle.

*   **Initialization**: Upon (automatic) initialization / first access, the component reads the `leaderboard.json` file into a `Map`. This read operation happens only once.
If the file doesn't exist or is invalid, an empty leaderboard is created.
*   **Read Operations**: All read requests via `getData()` use the in-memory cache.
*   **Write Operations**: Any call to `updateLeaderboard()` modifies the in-memory cache and immediately rewrites the leaderboard to the JSON.


## How does the LeaderboardComponent work (High Level)?
The following sequence diagram explain the high-level process by which the leaderboard times are displayed to the player:
<img width="1180" height="525" alt="Screenshot 2025-10-08 at 8 27 14 pm" src="https://github.com/user-attachments/assets/b029dbc6-3d64-4225-8740-7258439e76b6" />

The following sequence diagram explain the high-level process by which the leaderboard is updated:
<img width="1186" height="639" alt="Screenshot 2025-10-08 at 8 20 15 pm" src="https://github.com/user-attachments/assets/086fb27a-dec7-4d75-92c7-d1d2c007d889" />

### How to find the leaderboard display?
It can be found on the main menu as the **Leaderboard** button.
<img width="1440" height="900" alt="Screenshot 2025-10-09 at 10 15 08 am" src="https://github.com/user-attachments/assets/8bc79e97-baaa-4447-937d-16a06adc5d36" />

The display appears as so:
<img width="1440" height="900" alt="Screenshot 2025-10-09 at 10 15 14 am" src="https://github.com/user-attachments/assets/d962c42e-ea6b-4829-ae1e-6539ab9c6e8d" />

### LeaderboardEntryDisplay (UI Entry Screen)

When a player completes a level, the `LeaderboardEntryDisplay` UI component is shown.  
This screen prompts the player to enter their name, confirm their score, or skip entry.

- Displays the **completion time** in a formatted `mm:ss.ms` style.  
- Provides a **TextField** for name entry.  
- Includes **Confirm** and **Skip** buttons:
  - **Confirm** → Saves the name and time via `LeaderboardComponent`.  
  - **Skip** → Ignores entry and continues without saving.  
- Once an option is chosen, the UI disables further input and triggers the event:
  ```java
  entity.getEvents().trigger("leaderboardEntryComplete");
<img width="1920" height="1080" alt="Screenshot 2025-10-10 014924" src="https://github.com/user-attachments/assets/7d5f204c-0047-4147-9c75-83c86d357872" />
