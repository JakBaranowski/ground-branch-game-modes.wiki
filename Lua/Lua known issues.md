# Known issues and potential improvements

A list of known issues and potential improvements to game mode creation in Ground Branch.

## Known issues

### Respawning from 'Out of action' screen is not consistent.

When player respawns from the 'Out of action' screen:

* Whatever attribute of character controller that is returned by player.IsAlive(playerController) is not set to true,
* gamemode:PlayerCanEnterPlayArea(playerController) is not called
* gamemode:PlayerEnteredPlayArea(playerController) is not called

Fixes: 

* Respawn from 'Out of action' screen should reset player controller attribute returned by player.IsAlive(playerController) to true.
* Before player enters Play Area PlayerCanEnterPlayArea should be checked.
* After player enters Play Area PlayerEnteredPlayArea should be called.

## Potential improvements

### Add 'Respawn' option to ready room for round based game modes.

Fix: Respawn option should be availble for players in ready room in round base game modes the same way as it is for not round based game modes.

### Possibility to inspect and compare players inventory

Currently there is no way to inspect users inventory. The userdata returned by player.GetInventory(playerController) is not usubale.

Minimum fix: Set the __tostring of items userdata to return the class name of the item it represents.

### Spawning players and AI at any location


