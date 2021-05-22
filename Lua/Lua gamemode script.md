# gamemode.script

This is the class that defines your game mode. Various methods of this class are called by
the game you get to edit the code within these methods to create game modes.

## OnRoundStageSet(roundStage)

Parameters:

* roundStage [string] possible values:
    * "WaitingForReady" - Mission just started, or a round just finished, and players
    spawned in ready room.
    * "ReadyCountdown" - At least one player is ready to start.
    Starts the long count down to round start.
    * "PreRoundWait" - All players clicked ready, or the timer finished. Starts
    the short count down to round start. Players are already spawned in the game
    area, but the round has not started yet.
    * "InProgress" - The round has properly started and is currently in progress.
    * "PostRoundWait" - The round has finshed, but players are still in play area soon to
    be moved to ready room.

This method works as a callback for changing round stage. In other words code placed
within this method will be executed whenever a round stage is changed.

## PlayerInsertionPointChanged(playerState, insertionPoint)

Parameters:

* playerState [PlayerState] Information on player state. Dunno much more.
* insertionPoint [InsertionPoint] Information on the insertion point selected by the 
player. Dunno much more.

This method works as a callback for changing player insertion point. In other words code
placed within this method will be executed whenever a player selects or changes an
insertion point.

## PlayerReadyStatusChanged(playerState, readyStatus)

Parameters:

* playerState [PlayerState] Information on player state. Dunno much more.
* readyStatus [string] possible values:
    * "WaitingToReadyUp" - Mission just started, or a round just finished, and players
    spawned in ready room.
    * "DeclaredReady" - Player selected insertion point and therefore declared that they
    are ready to play.

This method works as a callback for changing player ready status. In other words code 
placed within this method will be executed whenever a player changes their ready status 
(currently more or less equal to selecting insertion point).