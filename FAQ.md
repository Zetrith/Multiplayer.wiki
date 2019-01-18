**I've installed the mod, but don't have the Multiplayer button in the main menu. What to do?**
- If the mod appears in the mod list, but the version in the description says {{version}}, then you've downloaded the wrong file. Make sure you have the Multiplayer.zip file.
- If you can't find the mod in the mod list, make sure the unzipped directory is only one level deep (not Multiplayer in Multiplayer).
- Download from here: https://github.com/Zetrith/Multiplayer/releases


**Is it one faction only?**  
Currently everyone is cooperatively playing exactly the same game, with same maps, in the same faction.  
Two player factions fighting will be more difficult to implement, because the game is hard coded in many places to only support one user-controlled faction. Nonetheless, PVP is still one of the main goals.


**Are mods supported?**  
Most mods aren't supported yet. Playing with no mods/only popular ones is strongly recommended, as that will make analyzing desyncs a lot easier. [**More info**](https://docs.google.com/document/d/1-zK_ltGBSYq9U5r8_K_cuLbZsjqjSPXtVSpAgdlLjcc)  


**Is dev mode supported in multiplayer?**  
[Debug mode](https://github.com/Zetrith/Multiplayer/wiki/Debug-mode) is available since version 0.4.


**Is the storyteller enabled?**  
Yes.


**Can I change my ingame username?**  
The username can be changed in the mod settings and set using -username=x command line argument


**Can I play singleplayer with the mod enabled?**  
Singleplayer games should be unaffected.


**Which RimWorld version should I be using?**  
The same one as the host. The latest version is always recommended though.


**What is the maximum amount of players online?**  
The mod is very lightweight and the number is probably quite big, but the default and recommended max is 8.

**Where can I find X on my computer?**  
For Windows:
- RimWorld installation: C:\Program Files (x86)\Steam\steamapps\common\RimWorld\
- Game's log file: [rimworld]\RimWorldWin64_Data\output_log.txt
- Arbiter's log file: [rimworld]\arbiter_log.txt
- Game's data (saves, replays and desync files): %USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\

Note that log files reset on game's startup.