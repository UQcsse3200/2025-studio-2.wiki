# Overview
The leaderboard page aims to spice up the game with some competition and interesting statistics about your time. This may increase replayability of the game as players aim to improve and beat their own and other's scores. It utilises the `LeaderboardComponent` to read, write, and update the `leaderboard.json` file.

## Usage
The user is prompted to enter their name and their time is displayed upon beating level 1. This immediately updates the leaderboard and the score can be viewed upon opening the leaderboard display. The user is not prompted for their name upon beating level 2 as it saves after being entered on the first level. The user can also choose to `skip` and not enter their time on the leaderboard.

## Leaderboard Sharing
The leaderboard is stored in a *very secure* **unhackable** `leaderboard.json` file. This is shared via players via the incredibly high-tech method of pushing and pulling the file via GitHub.

## How does the LeaderboardComponent work?
The following sequence diagram explain the high-level process by which the leaderboard times are displayed to the player:
<img width="1180" height="525" alt="Screenshot 2025-10-08 at 8 27 14 pm" src="https://github.com/user-attachments/assets/b029dbc6-3d64-4225-8740-7258439e76b6" />

The following sequence diagram explain the high-level process by which the leaderboard is updated:
<img width="1186" height="639" alt="Screenshot 2025-10-08 at 8 20 15 pm" src="https://github.com/user-attachments/assets/086fb27a-dec7-4d75-92c7-d1d2c007d889" />


### How to find the leaderboard display?
It can be found on the main menu as the **Leaderboard** button.
<img width="1440" height="900" alt="Screenshot 2025-10-09 at 10 15 08 am" src="https://github.com/user-attachments/assets/8bc79e97-baaa-4447-937d-16a06adc5d36" />

The display appears as so:
<img width="1440" height="900" alt="Screenshot 2025-10-09 at 10 15 14 am" src="https://github.com/user-attachments/assets/d962c42e-ea6b-4829-ae1e-6539ab9c6e8d" />
