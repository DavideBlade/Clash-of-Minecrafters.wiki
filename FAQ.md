# General help
###### What happens when a player joins the server?
Every time players join the server they are automatically teleported to the spawn set in the config. At spawn you could for example provide information about game play and main commands. This can be done by using informative signs or by placing NPCs that perform certain actions when clicked (for this an external plugin is needed: CoM does not provide this functionality at the moment).

# Building help
###### How i can edit island's schematic?
- **Clash of Minecrafters' method**: create a building and get the coordinates of the two opposite corners within which is located the construction. Type the [command to save schematic](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Commands) replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (**/plugins/CoM/Schematics**) and you will find your new "schem" file. <br></br>
_**Note**: if there is already a file with specified name it will be replaced._

- **WorldEdit** or **MCEdit**: create schematic of a building and be sure to set the _spawn_ (the spawn is the place where you are at the time of save/export of the schematic) on the place where the building is located on top of you and revolt north-east compared to you. Then replace the schematic file (**Island.schematic**) into schematics folder (**/plugins/CoM/Schematics**) with the new schematic saved/exported and restart your server.

###### How I can edit archer tower's schematic?
- **Clash of Minecrafters' method**: create a building and get the coordinates of the two opposite corners within which is located the construction. Type the [command to save schematic](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Commands) replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (**/plugins/CoM/Schematics**) and you will find your new "schem" file. <br></br>
_**Note**: if there is already a file with specified name it will be replaced._

- **WorldEdit** or **MCEdit**: create a schematic of a building and be sure to set the spawn (the spawn is the place where you are at the time of save/export of the schematic) in the middle of the construction. Then replace the schematic file (**ArcherTower.schematic**) into schematics folder (**/plugins/CoM/Schematics**) with the new schematic saved/exported and restart your server.

###### How i can edit extractors' schematic?
- **Clash of Minecrafters' method**: create a building and get the coordinates of the two opposite corners within which is located the construction. Type the [command to save schematic](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Commands) replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (**/plugins/CoM/Schematics**) and you will find your new "schem" file. <br></br>
_**Note**: if there is already a file with specified name it will be replaced._

- **WorldEdit** or **MCEdit**: create schematic of a building and replace the schematic file (**GoldExtractor.schematic/ElixirExtractor.schematic**) into schematics folder (**/plugins/CoM/Schematics**) with the new schematic saved/exported and restart your server. The extractor will be positioned based on where you are when you save (Eg. I save it when I'm behind it. When someone will buy the extractor, it will be placed in front of the player).

###### How i can get the buildings?
Open the GUI with **/upgrade** command. Click on an item in the menu and, if you have enough money, you can get the selected building that will be automatically positioned at the place where you are (you must be on your island).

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