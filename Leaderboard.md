# Overview
The leaderboard page aims to spice up the game with some competition and interesting statistics about your time. This may increase replayability of the game as players aim to improve and beat their own and other's scores. It utilises the `LeaderboardComponent` to read, write, and update the `leaderboard.json` file.

## Usage
The user is prompted to enter their name and their time is displayed upon beating level 1. This immediately updates the leaderboard and the score can be viewed upon opening the leaderboard display. The user is not prompted for their name upon beating level 2 as it saves after being entered on the first level. The user can also choose to `skip` and not enter their time on the leaderboard.

## Leaderboard Sharing
The leaderboard is stored in a *very secure* **unhackable** `leaderboard.json` file. This is shared via players via the incredibly high-tech method of pushing and pulling the file via GitHub.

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

## How does the LeaderboardComponent work (Low Level)?
Ignoring the overloads (which contain mostly the same logic and are mostly for testing purposes) the leaderboard contains the following function:

### Updating Leaderboard Times
```java 
public void updateLeaderboard(String name, long score) {
        HashMap<String, Long> leaderboard = readData();
        Long time = leaderboard.get(name);

        System.out.println(time);
        System.out.println(score);

        if (time == null || time > score) {
            leaderboard.put(name, score);
        }

        writeData(leaderboard);
    }
```

### Writing a Hashmap to the Json File
```java
public void writeData(HashMap<String, Long> map) {
        String json = converter.hashMapToJson(map);
        String[] lines = json.substring(1, json.length() - 1).split(",");

        try (FileWriter fw = new FileWriter(filePath)) {
            fw.write("{\n");
            for (int i = 0; i < lines.length; i++) {
                fw.write("  " + lines[i].trim());
                if (i != lines.length - 1) {
                    fw.write(",");
                }
                fw.write("\n");
            }
            fw.write("}\n");
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
```

### Reading the Json File into a Hashmap
```java
  public HashMap<String, Long> readData() {
        StringBuilder sb = new StringBuilder();
        try (BufferedReader br = new BufferedReader(new FileReader(this.filePath))) {

            // Read hashmap
            String line;
            while ((line = br.readLine()) != null) {
                sb.append(line);
            }

        } catch (FileNotFoundException e) {
            System.err.println("File not found: " + this.filePath);
            return null;
        } catch (IOException e) {
            System.err.println("Error reading file: " + e.getMessage());
            return null;
        }

        return this.converter.jsonToHashMap(sb.toString());
    }
```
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
