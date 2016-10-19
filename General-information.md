#Building help
######How i can edit island's schematic?
- **Clash of Minecrafters' method**:
<br>
Create a building and get the coordinates of the two opposite corners within which is located the construction. Type the [command to save schematic](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Commands) replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (**/plugins/CoM/Schematics**) and you will find your new "schem" file.
<br>_**Note**: if there is already a file with specified name it will be replaced._
<br><br>
- **WorldEdit** or **MCEdit**:
<br>
Create schematic of a building and be sure to set the _spawn_ (the spawn is the place where you are at the time of save/export of the schematic. Whether using **MCEdit** or **WorldEdit**) on the place where the building is located on top of you and revolt north-east compared to you. Then replace schematic file (**Island.schematic**) into schematics folder (**/plugins/CoM/Schematics**) with the new schematic saved/exported and restart your server.

######How i can edit archers tower's schematic?
- **Clash of Minecrafters' method**:
<br>
Create a building and get the coordinates of the two opposite corners within which is located the construction. Type the [command to save schematic](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Commands) replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (**/plugins/CoM/Schematics**) and you will find your new "schem" file.
<br>_**Note**: if there is already a file with specified name it will be replaced._
<br><br>
- **WorldEdit** or **MCEdit**:
<br>
Create schematic of a building and be sure to set the spawn (the spawn is the place where you are at the time of save/export of the schematic. Whether using **MCEdit** or **WorldEdit**) in the middle of the construction. Then replace schematic file (**ArcherTower.schematic**) into schematics folder (**/plugins/CoM/Schematics**) with the new schematic saved/exported and restart your server.

######How i can edit extractors' schematic?
- **Clash of Minecrafters' method**:
<br>
Create a building and get the coordinates of the two opposite corners within which is located the construction. Type the [command to save schematic](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Commands) replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (**/plugins/CoM/Schematics**) and you will find your new "schem" file.
<br>_**Note**: if there is already a file with specified name it will be replaced._
<br><br>
- **WorldEdit** or **MCEdit**:
<br>
Create schematic of a building and replace schematic file (**GoldExtractor.schematic/ElixirExtractor.schematic**) into schematics folder (**/plugins/CoM/Schematics**) with the new schematic saved/exported and restart your server. The extractor will be positioned based on where you are when you save (eg. You save it when you are behind it. The extractor when will be pasted, it will be placed in front of you).

######How i can get the buildings?
Open the gui with **/upgrade** command. Click on an item in the menu and, if you have enough money, you can get the selected building that will be automatically positioned at the place where you are (you must be into your island).

######I can destroy the building. Why?
Everyone can destroy their buildings as they may be annoying to some players. Obviously, if a building is destroyed, you won't lose anything. (Eg. If I destroy the gold extractor, i will continue to receive gold from the extractor).

***

#Island help
######Island world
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

######Where it creates the islands?
The islands are created in "Islands" world (already created and managed by the plugin). The islands are placed all over the world starting to 30,000,000 to -30,000,000.

***

#Player data help
######How saves the information of players?
Every premium player have an UUID that can recognize him though he changes the name. Each player who will join in the server will have its own personal file which will have the name of his UUID. Each file of the players can be found in "Players" folder.