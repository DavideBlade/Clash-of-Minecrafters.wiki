The players' villages (created with the **/island** command) are represented by islands generated in the "Villages" world. <br>

# World of islands
The "Villages" world is an empty, automatically generated world that does not need any world manager. <br>
The players' villages are placed all over the world from `x = z = 30,000,000` to `x = z = -30,000,000`. Between villages there is a fixed distance of 256 blocks where nothing can be built (unless you have permission). <br>
For better fairness among players, only `plains` biome will exist in this world. <br>

World rules:
Rules | Value
------------ | -------------
doDaylightCycle | true
doMobSpawning | false
keepInventory | false
mobGriefing | false
showDeathMessages | false
PvP | Disabled
Difficulty | Easy
Auto save | true

In the "Villages" world, animal spawn is not allowed (not even through the `/summon` command).

# Functionality
Within their own village players can build and destroy (like on a SkyBlock server) and can place buildings, such as the archer's tower or the extractors, purchased in the shop (**/upgrade**) with gems, gold or elixir. <br>
Each village has a maximum size (based on the expansions specified in the `config.yml` and the size of the schematic) out of which it is not possible to interact in any way. <br>

Players can teleport to their own island with the **/island** command and can move the spawn with the **/island setspawn** command. <br>

The villages of players with a [clan](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Clan) can be attacked during the clan war. When this happens, a guardian is spawned at the island spawn, and if the attacked player has purchased an archer tower, an archer is spawned above the tower; they will defend the village from the enemy player. <br>
Read more about wars, attacks, and guardians [here](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Wars-and-raids). <br>

Islands are buildings and as such they are stored as schematic. More information on the [dedicated page](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Buildings).

# Anti-grief
By default, players without permission cannot interact with other players' villages (except during raids). Consequently, they cannot destroy item frames, open chests, fill buckets, remove or place blocks, etc. <br>
Additionally, to prevent griefing, pistons that interact with blocks are disabled in the world of villages. It is still possible to use them, as long as they do not move any blocks.