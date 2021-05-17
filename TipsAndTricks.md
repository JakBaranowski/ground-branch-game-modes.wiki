
[Back to home](/Home.md)

# Tips and tricks

## Start simple

If you're creating a new game mode start with the simplest mission set up that fullfills
your game mode requirements.

## Play test often

Remember to play test often. Hardest mistake to find is the one that you made a long time
ago. For example this could look like this:

1. Create/modify a game mode script,
2. Create/modify a simple mission for the game mode script,
3. Play a bit,
4. Check the log files,

Make this a habbit, prepare a simple mission that will allow you to check if everything
works quickly. Don't create elaborate missions or game modes in one go, do it iteratively.

## Check log files when debugging

Ground Branch logs are stored in `%localAppData%\GroundBranch\Saved\Logs\`. If you 
encounter any issues check the logs. Most probably there's some info on why stuff doesn't
work.

Better yet you can "follow" the log while test playing - this will make it easier to 
find the log that interest you. To do that open Git for Windows (or any other bash 
terminal) and execute the following command:

```
tail -f ~/AppData/Local/GroundBranch/Saved/Logs/GroundBranch.log
```

It may fail if the file does not exist, i.e.: if the game was not started yet. To resolve
just launch Ground Branch.
