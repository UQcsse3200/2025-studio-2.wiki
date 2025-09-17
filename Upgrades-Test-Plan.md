# Player Upgrades Test Plan 

To fully test the UpgradesComponent class, every method must be tested. This will involve checking multiple scenarios involving collecting an upgrade. InventoryComponent will be used to help with this. 

## UpgradesComponent Class 

This class holds the logic for the upgrades collection. 

Four scenarios will be tested regarding player upgrades: 

`upgradeStartsUncollected()` 

Tested as a unit test and checks that an upgrade is not in the players inventory before collection. 

`upgradeCollectMarksAsCollected()` 

Tested as a unit test and checks that when the player collides with an upgrade, it is actually collected to its proper inventory location. 


`cannotCollectSameUpgradeAgain()`

Tested as a unit test and checks that when the player collected an upgrade it cannot be collected to inventory again. 

`canCollectMultipleDifferentUpgrades()`

Tested as a unit test and checks that multiple different types of upgrades can be collected to inventory. 
 