The framework provides some helper functions to test your dynamic spawns implementation for bugs and inconsistencies. These are generally contained within the `::DynamicSpawns.Tests` namespace.

* [Validating registered spawnables](#validating-registered-spawnables)
	* [Validating parties](#validating-parties)
	* [Validating unit blocks](#validating-unit-blocks)
	* [Validating units](#validating-units)
    * [Validating vanilla party](#validating-vanilla-party)
* [Printing party spawns in console](#printing-party-spawns-in-console)	
	* [Printing the spawns of a party](#printing-the-spawns-of-a-party)
	* [Printing the average spawn of a party](#printing-the-average-spawn-of-a-party)    
	* [Printing the spawns of a vanilla party](#printing-the-spawns-of-a-vanilla-party)
	* [Printing the average spawn of a vanilla party](#printing-the-average-spawn-of-a-vanilla-party)
	* [Default IdealSize in Main Menu](#default-idealsize-in-main-menu)
* [Spawning a world party](#spawning-a-world-party)

## Validating registered spawnables
```squirrel
::DynamicSpawns.Tests.checkAll( _printInfo = true, _printWarnings = true )
// _printInfo, _printWarnings are booleans
```
This is the go to function that you will use most of the time. It will go through each registered party, unitblock and unit and call `checkPartyDef`, `checkUnitBlockDef` and `checkUnitDef` on each respectively, and go through all vanilla parties and call `checkVanillaParty` on them.

### Validating parties
```squirrel
::DynamicSpawns.Tests.checkPartyDef( _partyKey, _partyDef, _printInfo = true, _printWarnings = true )
// _partyKey is a string
// _partyDef is a table
// _printInfo, _printWarnings are booleans
```
Checks `_partyDef` for consistency. It verifies that all defs defined within the party are correctly formatted and use correct IDs.

### Validating unit blocks
```squirrel
::DynamicSpawns.Tests.checkUnitBlockDef( _unitBlockKey, _unitBlockDef, _printInfo = true, _printWarnings = true )
// _unitBlockKey is a string
// _unitBlockDef is a table
// _printInfo, _printWarnings are booleans
```
Checks `_unitBlockDef` for consistency. It verifies that all the defs defined within it are correctly formatted and use correct IDs.

### Validating units
```squirrel
::DynamicSpawns.Tests.checkUnitDef( _unitKey, _unitDef, _printInfo = true, _printWarnings = true )
// _unitKey is a string
// _unitDef is a table
// _printInfo, _printWarnings are booleans
```
Checks `_unitDef` for consistency. It verifies that all the defs defined within it are correctly formatted and use correct IDs.

### Validating vanilla party
```squirrel
::DynamicSpawns.Tests.checkVanillaParty( _vanillyKey, _vanillaParty, _printInfo = true, _printWarnings = true )
// _vanillyKey is a string
// _vanillaParty is a table
// _printInfo, _printWarnings are booleans
```
Validates that the vanilla party has a dynamic spawns party associated with it.

## Printing party spawns in console
The framework provides several helper functions to "spawn" your dynamic parties, and vanilla parties, via the Dev Console. This will print the spawn information to the log. This is very helpful to iterate over your design, change parameters and see quickly the results of your changes, and compare them to vanilla parties if you like.

### Printing the spawns of a party
```squirrel
::DynamicSpawns.Tests.printSpawn( _partyID, _resources, _fixedResources = false, _detailedLogging = false )
// _partyID is a string that must be the id of a registered party
// _resources is a float or integer
// _fixedResources is a boolean
// _detailedLoggig is a boolean
```
Spawns the dynamic party and prints the spawn information to the log. If `_fixedResources` is false then `_resources` is multiplied by a random float between 0.7 and 1.0 to mimic vanilla resources scaling. If `_detailedLogging` is true, it prints in detail each cycle of the spawning process.

### Printing the average spawn of a party
```squirrel
::DynamicSpawns.Tests.printSpawnAverage( _partyID, _resources, _fixedResources = false, _iterations = 500 )
// _partyID is a string
// _resources is a float or integer
// _fixedResources is a boolean
// _iterations is an integer
```
Spawns the given party `_iterations` times and prints the average numbers of each unit spawned. If `_fixedResources` is false then for each iteration the resources used are `_resources` multiplied by a random float between 0.7 and 1.0 to mimic vanilla resources scaling.

### Printing the spawns of a vanilla party
```squirrel
::DynamicSpawns.Tests.printVanillaSpawn( _vanillaPartyList, _resources, _fixedResources = false )
// _vanillaPartyList is a string or array
// _resources is a float or integer
// _fixedResources is a boolean
```
If `_vanillaPartyList` is a string it must be a key in the `::Const.World.Spawns` table and lead to an array of tables which are vanilla party definitions. Calls `::DynamicSpawns.Tests.getAverageSpawnVanilla(_vanillaPartyList, _resources, _fixedResources, 1)`.

### Printing the average spawn of a vanilla party
```squirrel
::DynamicSpawns.Tests.printVanillaSpawnAverage( _vanillaPartyList, _resources, _fixedResources = false, _iterations = 500 )
// _vanillaPartyList is a string or array
// _resources is a float or integer
// _fixedResources is a boolean
// _iteration is an integer
```
If `_vanillaPartyList` is a string it must be a key in the `::Const.World.Spawns` table and lead to an array of tables which are vanilla party definitions. Uses the vanilla algorithm used in `::Const.World.Common.addUnitsToCombat` function to choose a vanilla party given `_resources`. If `_fixedResources` is true then it will choose the highest cost party closest to `_fixedResources` instead of using the vanilla algorithm in the `addUnitsToCombat` function. Repeats this process a total of `_iterations` times and prints the averages to log.

### Default IdealSize in Main Menu
Parties for whom a custom `generateIdealSize` function is not defined, when spawned using the Dev Console on the Main Menu, use a default ideal size of 12. You can change the value of this default ideal size by:
```squirrel
::DynamicSpawns.Const.MainMenuIdealSize = 12;
```

## Spawning a World Party
```squirrel
::DynamicSpawns.Tests.spawnWorldParty( _spawn, _resources, _tile = null, _factionType = ::Const.FactionType.Bandits )
// _spawn is a vanilla party
// _resources is an integer or float
// _tile is a world tile
// _factionType is a faction type from ::Const.FactionType
```
Spawns a world party at `_tile` belonging to the faction given by `_factionType`. If `_tile` is null the party is spawned south-west of the player party at square coordinates x-2 and y-2.