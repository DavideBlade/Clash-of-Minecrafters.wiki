# General help
###### What happens when a player joins the server?
Every time players join the server they are automatically teleported to the spawn set in the config. At spawn you could for example provide information about game play and main commands. This can be done by using informative signs or by placing NPCs that perform certain actions when clicked (for this an external plugin is needed: CoM does not provide this functionality at the moment).

# Building help
###### How can I edit the building schematics?
- **Internal method**: create a building and get the coordinates of two opposite corners within which is located the construction. Use the command **/schem save** replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (`/plugins/CoM/Schematics`) and you will find your new `.schem` file. <br>
_Note: if there is already a file with the same name, it will be replaced._

- **WorldEdit method**: create the schematic of the building you want to use with WorldEdit, MCEdit or other software that uses the new [Sponge](https://github.com/SpongePowered/Schematic-Specification) format or the old [MCEdit](http://www.mcedit.net/) (both versions are supported thanks to a legacy compatibility layer provided by the WorldEdit plugin). Then move the generated `.schematic` file to the folder `/plugins/CoM/Schematics`. <br>

For both methods, there is no need to restart the server. <br>
Listed below are the names that `.schem` or `.schematic` files must have in order to be detected, depending on the construction they represent:
Building | File name
------------ | -------------
Island | Island
Archer tower| ArcherTower
Elixir extractor | ElixirExtractor
Gold extractor | GoldExtractor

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