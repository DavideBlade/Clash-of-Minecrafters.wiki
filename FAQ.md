# General help
###### What happens when a player joins the server?
Every time players join the server they are automatically teleported to the spawn set in the config. At spawn you could for example provide information about game play and main commands. This can be done by using informative signs or by placing NPCs that perform certain actions when clicked (for this an external plugin is needed: CoM does not provide this functionality at the moment).

# Building help
###### How can I edit the building schematics?
You can find all the information in the [dedicated section](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Buildings#edit-schematic) on the [buildings page](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Buildings).

###### How can I get the buildings (extractors, archer tower...)?
With the **/upgrade** command: click on an item in the menu and, if you have enough funds, you can get the selected building which will automatically be placed in the place where you are (you must be on your island).

###### I can destroy the building. Why?
Everyone can destroy their buildings as they may be annoying to some players. Obviously, if a building is destroyed, you won't lose anything. (Eg. If I destroy the gold extractor, I will continue to receive gold from the extractor).

***

# Island help
###### Island world
Rules | Value
------------ | -------------
doDaylightCycle | true
doMobSpawning | false
keepInventory | false
mobGriefing | false
showDeathMessages | false
PvP | Disabled
Difficulty | Easy
AutoSave | true
Animal spawn | false

* It is created and loaded automatically without the need of worlds managers.
* It is an empty world.
* The world name is "Islands".

###### Where it creates the islands?
The islands are created in "Islands" world (already created and managed by the plugin). The islands are placed all over the world starting to 30,000,000 to -30,000,000.

***

# Player data help
###### How saves the information of players?
Each premium player has an UUID that allows to recognise him even if he changes the name. Each player who will join the server will have its own personal file which will have his name and his UUID. Each file of the players can be found in "Players" folder.