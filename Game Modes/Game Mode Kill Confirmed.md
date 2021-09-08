In Kill Confirmed you need to locate, neutralize and confirm elimination of all
HVTs in the area of operation.

**Type:** Solo, Coop, PvE.

**Players:** 1-8.

## Downloads

* [Stable release](https://github.com/JakBaranowski/ground-branch-game-modes/releases/latest/download/KillConfirmed.zip) offers the least buggy version of Kill Confirmed.
* [Latest release](https://github.com/JakBaranowski/ground-branch-game-modes/releases/download/v0.3-beta.23/KillConfirmed.zip) offers the latest version of Kill Confirmed.

**[Game Mode Installation and Updating](game-mode-installation-and-updating)**

## Objectives

* Find and neutralize all HVTs, 
* Confirm each HVT kill, 
* Extract via exfil point.

**Note:** Due to the fact that the game stops tracking AI character the moment 
the AI is neutralized the kill is confirmed by walking over the place where the
AI died, not where it's body is.

## Settings

* **Expected HVTs** - the amount of High Value Targets that will spawn in mission.
* **Expected resistance** - impacts the amount of enemies that will spawn in mission. 
The final Opposing Force count takes player count and this setting into account. 
* **Spawn AI by** - method that will be used for selecting the order of AI spawns:
    * **Group** - favours big groups of enemies in few places.
    * **Priority** - favours even distribiution of enemies on the map.
    * **Random** - spawn points are selected randomly.

## Additional notes

* All High Value Targets wear Utility Cover head gear, and have the LowVis AI class. 
* High Value Target last known locations are marked on the map.
* Once an HVT is neutralized, but not yet confirmed eliminated, a world prompt will
be displayed to guide the players to where they need to go to confirm the kill.
* Once all HVTs are eliminated a world prompt will appear in order to guide players
to the extraction point.
* All world prompts will appear for 5 seconds every 15 seconds.
