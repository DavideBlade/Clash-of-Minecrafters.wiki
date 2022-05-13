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

###### How do the extractors work? How do they produce resources?
Extractors, from the moment they are purchased in the shop (`/upgrade`), start extracting resources regardless of whether the player is online or not. When the maximum capacity is reached, the extractors will stop. <br>
Depending on the level the player has unlocked, the extractors will produce more or less, will have more or less capacity to hold resources, etc. These statistics are all configurable (see [here](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Configuration#extractors)). <br>
To check own extractors (such as how many resources they contain) can be used the `/extractors` command. To collect resources you can use the `/extractors collect` command. <br>
When you upgrade an extractor, the resources are automatically collected.

***

# Player data help
###### Where can I find the data of a player?
Each player on the server has his own file (in the `Players` folder) named with his UUID. <br>

The UUID is generated in 2 different ways depending on the mode in which the server is running:
* online-mode: if the server is in online-mode, the UUID of the players is permanent even if the name changes (for example, my UUID will be always and only `a1793bf6-20d4-48a9-92cd-8182a8d6a236`, even if one day I will change the name of my account)
* offline-mode: UUIDs are generated based on the player's name, so when the name changes, the UUID will change

So, in offline-mode, if a player changes name, his progress will be automatically lost. On the other hand, in online-mode, players will not lose their data when their name is changed.

**Note**: if for some reason the server switches from online mode to offline mode or vice versa, the method used to create UUIDs will also change, generating serious inconsistencies!