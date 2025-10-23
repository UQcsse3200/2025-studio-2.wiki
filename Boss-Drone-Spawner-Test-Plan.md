To validate the boss drone spawning behaviour, we test the `BossSpawnerComponent` which handles position-based trigger activation and drone spawning. The component monitors player progression through the level and spawns self-destruct drones when the player reaches specific X-position thresholds. A maximum of 3 drones are spawned across all triggers, with rapid deployment upon each trigger activation.

## Component Overview
The `BossSpawnerComponent` provides the following key behaviours:
* Trigger Monitoring: Tracks player X-position against configured thresholds
* Rapid Drone Deployment: Spawns all remaining drones immediately when triggers activate
* Maximum Limit Enforcement: Caps total drone spawns at 3 across all triggers
* Clean-up Management: Tracks spawned drones for proper disposal on level reset
* Event Integration: Triggers boss animation events for visual feedback

## Test Strategy
Unit tests focus on the core spawning logic without requiring complex physics or rendering dependencies. Mockito is used to mock the EntityService and EventHandler, while real Entity objects handle position tracking.

## BossSpawnerComponentTest Coverage
### Initialisation & Configuration
* `createsWithTriggers()` - Verifies component initializes with correct trigger count and default limits 3 max
* `addsNewTriggerDynamically()` - Confirms runtime trigger addition via `addSpawnTrigger()`
* `handlesEmptyTriggerList()` - Ensures handling of empty trigger configurations

### Trigger Activation Logic
* `doesNotActivateTriggerWhenPlayerNotAtPosition()` - Confirms no activation when player hasn't reached threshold

### Reset & Cleanup
`resetTriggers_allowsRetriggeringPhase()` - Verifies reset functionality enables trigger reactivation and phase restart
`handlesEmptyEntityService_gracefully()` - Ensures safe operation when entity service returns empty entity list
`duringInitialCooldown_noDroneCreated_withoutAssets()` - Confirms cooldown management prevents drone creation during asset loading
`testPrivateCleanupDeadDrones()` - Validates internal dead drone cleanup via reflection
`testPrivateGetActiveDroneCount()` - Tests internal active drone counting logic via reflection

##Internal Method Testing (Reflection)
`testPrivateGetSpawnPositionAroundBoss() `- Verifies drone spawn position calculation relative to boss
`testPrivateFindPlayer()` - Tests internal player detection logic
`testPrivateUpdateSpawning()` - Validates internal spawning state management
`testPrivateCheckSpawnTriggers()` - Tests internal trigger activation logic
`testPrivateStartSpawningPhase()` - Verifies internal phase initialization and event triggering

##Configuration & Dynamic Behaviour
`testPhaseConfigConstructor()` - Validates PhaseConfig inner class constructor and field assignment

## Event Flow Verification
Successful drone spawning triggers the following event sequence:

`spawningPhaseStart` (with phase index) - Signals start of drone deployment

`generateDroneStart` - Triggers boss spawning animation

`droneSpawned `(per drone) - Individual drone creation notifications

## Integration Points
The component integrates with:
`EntityService` - For player detection and drone registration
`EnemyFactory` - For drone entity creation (`createBossSelfDestructDrone`)
`BossAnimationController` - Via `generateDroneStart` event for visual feedback
`GameTime` - For spawn cooldown management 

## Test Data Considerations
* Trigger Positions: Configured based on level design (e.g., X=10, 20, 30)
* Player Progression: Simulated by setting player position directly in tests
* Boss Position: Fixed or mocked for spawn position calculations

Service Dependencies: Mocked to isolate component logic