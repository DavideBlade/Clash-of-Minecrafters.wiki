# General help
### What happens when a player joins the server?
Every time players join the server they are automatically teleported to the spawn point set in the `config.yml` (if enabled). At spawn you could for example provide information about game play and main commands. This can be done by using informative signs or by placing NPCs that perform certain actions when clicked (for this an external plugin is needed: CoM does not provide this functionality at the moment).

# Building help
### How can I edit the building schematics?
You can find all the information in the [dedicated section](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Buildings#edit-schematic) on the [buildings page](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Buildings). <br><br>


### How can I get the buildings (extractors, archer tower...)?
With the **/upgrade** command: click on an item in the menu and, if you have enough funds, you can get the selected building which will automatically be placed in the place where you are (you must be on your island). <br><br>


### I can destroy the building. Why?
Everyone can destroy their buildings as they may be annoying to some players. Obviously, if a building is destroyed, you won't lose anything. (Eg. If I destroy the gold extractor, I will continue to receive gold from the extractor). <br><br>


### How do the extractors work? How do they produce resources?
Extractors, from the moment they are purchased in the shop (`/upgrade`), start extracting resources regardless of whether the player is online or not. When the maximum capacity is reached, the extractors will stop. <br>
Depending on the level the player has unlocked, the extractors will produce more or less, will have more or less capacity to hold resources, etc. These statistics are all configurable (see [here](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Configuration#extractors)). <br>
To check own extractors (such as how many resources they contain) can be used the `/extractors` command. To collect resources you can use the `/extractors collect` command. <br>
When you upgrade an extractor, the resources are automatically collected. <br><br>


### How do I disable a building?
It is very simple: just delete the corresponding section in `config.yml`. Once the building is disabled, if there is previous data, players will not lose their progress (this allows them to restore it if needed) but they will no longer receive any benefits from the buildings. Look at [this table](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/FAQ#what-happens-when-a-building-is-disabled) to learn in detail what happens when a building is disabled. <br>
**Note**: in case of missing or invalid data, the loading of a building's levels will stop at that level. To fix the problem, simply correct the error. No data will be lost. The only inconvenience is that until the error is fixed, players will not receive benefits (as summarized in [this table](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/FAQ#what-happens-when-a-building-is-disabled)) if the level they have unlocked is greater than or equal to the level containing the problems.<br><br>


### What happens when a building is disabled?
Each building acts slightly differently while disabled. The following table summarizes these behaviors.
Building | Behavior
------------ | -------------
Town hall | Will no longer provide statistics to the island guardian
Elixir & gold extractor | They will stop producing resources
Archer tower | Will no longer be operating (will not be activated during raids)

For any type of building, upgrade functionality will be blocked: the **/upgrade** menu will not show the relevant item to upgrade them. If all building types become disabled, the **/upgrade** command will not open any upgrade menu. <br><br>


### How do I restore a disabled building?
You just add the settings again (with the values you prefer) in the `config.yml`. Players will automatically get the levels they already had unlocked before the disabling. <br>
**Warning!** If players have a higher level than currently configured (for example, if there are 5 levels in the `config.yml` but some players unlocked up to level 10 when they existed) they will end up graphically with level 0, even though the old unlocked level will still be stored on the database. This means that they will not get any benefits, and if they proceed to purchase any **/upgrade** they will start over as if they had never unlocked any upgrades. If they do not make any purchases, however, the old level will remain stored in the database. So, if all levels are ever restored in multiple steps (first up to 5 and then up to 10), players who did not purchase any upgrades via **/upgrade** will eventually get their old level back. <br><br>


### If it is not recommended, why does the internal schematic format exist?
Because if someone for some reason can't stand the idea of having WorldEdit installed on their server or wants to run quick tests without installing another plugin, they have an alternative available. Although clearly less performant.

***

# Player data help
### Where can I find the data of a player?
Player data can be saved on files or on a MySQL database. In any case, each player is identified by his UUID:
* if you choose to use files, the player will have a specific file (in the `Players` folder) named with his UUID
* if you choose the MySQL database there will be the `CoM` table which, for each player, will contain a record (row) uniquely identified by the player`s UUID

For more information on UUIDs read the [dedicated explanation](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/FAQ/_edit#how-do-uuids-work-and-what-happens-if-a-player-changes-his-name). <br><br>


### How do UUIDs work and what happens if a player changes his name?
The UUIDs are generated in 2 different ways depending on the mode in which the server is running:
* online-mode: if the server is in online-mode, the UUID of the players is permanent even if the name changes (for example, my UUID will be always and only `a1793bf6-20d4-48a9-92cd-8182a8d6a236`, even if one day I will change the name of my account)
* offline-mode: UUIDs are generated based on the player's name, so when the name changes, the UUID will change

So, in offline-mode, if a player changes name, his progress will be automatically lost. On the other hand, in online-mode, players will not lose their data when their name is changed.

**Note**: if for some reason the server switches from online mode to offline mode or vice versa, the method used to create UUIDs will also change, generating serious inconsistencies! <br><br>


### What happens if errors occur with the database?
There is a diagnostic system that records all errors that occur during normal server operation. These logs provide tools to investigate and resolve anomalies that may occur and eventually restore (manually) player data without loss. <br>

Each error is stored in a dedicated `.txt` file that is located in the main plugin folder and whose name begins with `sqlerror`.
It will contain the following information:
1. Date and time when the error occurred (in the format day-month-year)
2. Target of the query (e.g. UUID: `a1793bf6-20d4-48a9-92cd-8182a8d6a236`)
3. The goal/action the query wanted to accomplish (e.g., set gems to 10; get player clan...)
4. Dump of the target data (e.g. Gems: 10, Gold: 0, Trophies: 20...)
5. Error details
6. Stack trace of the error

The dump of data is (obviously) available *only* if the database server is reachable (i.e., there is connection). <br>