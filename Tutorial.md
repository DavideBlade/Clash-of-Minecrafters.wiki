# General
When players join the server, they are automatically teleported to the spawn set in the config.
At spawn you could for example provide information about game play and main commands.
This can be done by using informative signs or by placing NPCs that perform certain actions when clicked (for this an external plugin is needed: CoM does not provide this functionality at the moment).

<br><br>
***

# Clans
When a player enters in the server can choose a **clan** created by another player (_/clan join_) or create one (_/clan create_).
The clans have different levels for which is required always more experience. A clan can get experience only through the raids of its members.

<br><br>
***

# Islands
The world 'Islands' is automatically generated and does not need a world manager.
It is an empty world that will contain the individual "islands" created by players with the /island command.
The islands represent the players' villages where they can place their various buildings.
The players can create an **island** (_/island_) where they can build whatever they want (like on SkyBlock server). When the island is attacked, will spawn a guardian and an archer (if the player has bought the archer tower) which will defend the island from enemy incursions. In their island, it is also possible to construct a gold **extractor**, one of the elixir and one **tower of the archers** by buying them with gold, elixir or gems in the shop (_/upgrade_).
# Buildings
There are 3 types of constructions at the moment:
- Archer Tower
<screen>.
- Elixir extractor
<screen>.
- Gold extractor
<screen>

Each building can be upgraded (/upgrade) by spending in-game currencies.
<screen GUI /upgrade>.
The higher the level of the extractors, the higher their hourly production.
The higher the level of the archer tower, the more damage it will inflict on invaders.
The upgrades of the 3 structures are configurable:
<screen config>.

<br><br>
***

# Shop
The players can also buy items or other stuff in the **shop** (configurable in the config and usable with the command _/shop_) using gems, gold or elixir.

<br><br>
***

# Currencies: gems, gold and elixir
There are 3 in-game currencies (in addition to trophies):
- Gold
- Elixir
- Gems

At first, the players haven't money so you can create a sell-shop (in config.yml) where you give **gems**, **gold** or **elixir** in exchange of items. The players can also get gold or elixir by doing raids or by purchasing the extractors.
The gems, gold and elixir can be also used in a shop (editable in config) where players will get various stuff.

<br><br>
***

# Wars and raids
Each hour start a clan **war** which lasts an hour (for check the war's status use the command _/war state_). In this time period, the players can do **raids** (_/raid_) into enemy islands. If the raid is won (by killing the island's guardian with 20 hearts), the raider gets a reward (in gold, elixir or gems), EXP for the own clan and some trophies. If it's lost, the raider will lose the trophies and resources.

<br><br>
***

# Trophies
Each player has own **trophies** that can be won or lost during the raids. To check how many trophies has a player just use the command _/trophies_.