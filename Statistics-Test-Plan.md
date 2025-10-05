# Statistics Test Plan
To fully test the StatsTracker class, relevant methods of the class need to be tested. To help with this several getter methods have been implemented to detect for relevant flags. Additional information such as vector directions may also be tested to ensure correctness.

## PlayerActions Class
This class holds the logic for the player's entire action scope. This includes walking, stopping, jumping, landing, sprinting, dashing, interacting, crouching and auxiliary functionality such as updating speed and momentum.

`create`

This method is purely an initialiser and holds the listeners for all other actions. This method's correctness can be ensured by testing all its subsidiary actions.