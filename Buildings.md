Buildings are stored on file and can be changed as desired at any time. <br>

# Building list
There are currently 4 constructions:
- Island
- Archer Tower
- Elixir extractor
- Gold extractor

Except for the island, buildings can generally be upgraded (**/upgrade**) by spending in-game currencies. Each level will give better statistics, configurable in `config.yml` (read the [dedicated page](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/Configuration)). <br>
**Note**: if, in the `config.yml`, the building section is deleted, the related item for upgrading in the **/upgrade** menu will not be shown. If all builds are disabled, the **/upgrade** command will not open any menus.

# File format
There are two formats for building files: the WorldEdit one (which requires the plugin) and the internal one (which does not require any dependency), which however is not recommended as it does not have some features. <br>
The WorldEdit format uses `.schematic` files while the internal format uses `.schem` files. <br>
To learn how to modify a construction read the related FAQ [here](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/FAQ#building-help). <br>

Below a short list of the characteristics of the 2 formats. <br>
| Property | WorldEdit | Internal |
| --- | --- | --- |
| File size | Small | Medium/large |
| Support for entities (mobs, paintings, item frames...)? | Yes | No |
| Support for container blocks (chests, brewing stands...)? | Yes | No |
| Support for signs? | Yes | No |

Why does the internal format exist? [Here](https://github.com/DavideBlade/Clash-of-Minecrafters/wiki/FAQ#if-it-is-not-recommended-why-does-the-internal-schematic-format-exist) the answer. <br>

# Edit schematic
Depending on the format used (set in the `config.yml`), there are 2 methods to change the constructions:
- **Internal format**: create a building and get the coordinates of two opposite corners within which is located the construction. Use the command **/schem save** replacing variables (x1, y1, z1, x2, y2, z2) with the coordinates taken previously. Go to schematics folder (`/plugins/CoM/Schematics`) and you will find your new `.schem` file. <br>
_Note: if there is already a file with the same name, it will be replaced._

- **WorldEdit format**: create the schematic of the building you want to use with WorldEdit, MCEdit or other software that uses the new [Sponge](https://github.com/SpongePowered/Schematic-Specification) format or the old [MCEdit](http://www.mcedit.net/) (both versions are supported thanks to a legacy compatibility layer provided by the WorldEdit plugin). Then move the generated `.schematic` file to the folder `/plugins/CoM/Schematics`. <br>

For both methods, there is no need to restart the server. <br>
Listed below are the names that `.schem` or `.schematic` files must have in order to be detected, depending on the construction they represent:
Building | File name
------------ | -------------
Island | Island
Archer tower| ArcherTower
Elixir extractor | ElixirExtractor
Gold extractor | GoldExtractor