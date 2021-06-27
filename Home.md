# Ground Branch game modes

## Recommended tools

### Visual Studio Code

You can edit lua scripts and csv tables using any text editor but I recommend using
[Visual Studio Code](https://code.visualstudio.com/) it's free and has all the features 
you'll need.

There are hundreds of Lua extensions availble for VS Code, feel free to use any, but I use
[Lua by sumneko](https://marketplace.visualstudio.com/items?itemName=sumneko.lua).

### Git for Windows

Moreover, I recommend using [Git for Windows](https://gitforwindows.org/). Not only will
it allow you to clone this repo (or even contribute to it) it will also allow you to 
easily `tail` the Ground Branch log file, which in turn will help you debug issue with
your game mode (or discover the issue is with Ground Branch ;-) ).

Of course any bash terminal will do. You can probably do all of the stuff described here
using PowerShell, however I use Git for Windows, and any "terminal code" mentioned here
will be written in bash.

## Keep in mind

Ground Branch is in Early Access and a lot of it is still subject to change. Some stuff
may not be implemented yet, work poorly, require workarounds or not work at all. Don't get 
discouraged or blame the devs. It's really awesome that they shared the tools we use here
with community in such an early stage. Go tell them you appreciate this.

## Quick bits

### Game modes

Installation and game mode guides.

[Docs](game-modes)

### Lua scripts

Lua scripts in this directory define the rules of game modes availble in Ground Branch.

[Docs](lua-home)

Directory: 
[/GroundBranch/Content/GroundBranch/Lua/](https://github.com/JakBaranowski/ground-branch-game-modes/tree/main/GroundBranch/Content/GroundBranch/Lua)

### Localization tables

This directory contains tables with text localizations in a `.csv` format. We'll be mostly
interested with the contents of the `/en/` as far as I know only English is supported at
the moment. Also, this makes stuff simpler. :P

[Docs](mission-home)

Directory: 
[/GroundBranch/Content/Localization/GroundBranch/](https://github.com/JakBaranowski/ground-branch-game-modes/tree/main/GroundBranch/Content/Localization/GroundBranch)

### Mission files

Mission files contain all enemy, objectives etc. placement on specified maps. Mission 
files will be located in folders named the same as the map they are assigned to. Don't try
to edit theese with code editors.

[Docs](localisation-tables)

Directory: [/GroundBranch/Content/GroundBranch/Mission/](https://github.com/JakBaranowski/ground-branch-game-modes/tree/main/GroundBranch/Content/GroundBranch/Mission/)

### General tips and tricks

[Docs](Tips-And-Tricks)
