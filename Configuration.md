# Menus
Menus can be used as general menus, e.g. server navigation menus (items that teleport to the island, spawn...) or as shops for items.
### Settings
* **Row**: number of menu lines, between 1 and 6 inclusive
* **Title**: title of the menu (use '&' for colors)

Example of inventory with 3 `rows` and `title` "Inventory":
<br>
![Inventory example](https://i.imgur.com/fgbiBtO.png)


***

<br>

# Item customization
You can build the item you prefer with the wide range of options available, explained below.

## Durability
Damageable items, such as tools, have a durability that decreases as you use them. For example, if you dig with a pickaxe, it will wear out and its 'life' will be reduced.
<br>You can set the damage they must have received. In the example below, the damage is 1203 (1561-1203=358).
<br><br>
![Sword with 358 of durability](https://i.imgur.com/3DoZlIc.jpeg)

## Head
Skins are downloaded from both the server and the client: when creating menus (when executing the **/open** command) skins are downloaded from the server (in a method that does not freeze/delay the server and generally takes a fraction of a second). Once downloaded, the menu is shown to the player.
<br>Subsequently, these skins must also be downloaded from the client for rendering. This operation takes a variable amount of time depending on the number of heads in the menu but generally takes less than 1 second and does not cause lag in the client (the player can click on a head even if it has not yet displayed the skin).

Skin textures are not downloaded every time but remain in the server cache for 60 minutes after the last use, after which they must be downloaded again. This means that if the same head (same owner!) is used several times it will remain in the cache reducing the time it takes for the menu to be displayed. The time that the client keeps downloaded skins in memory is not known, but a kind of cache is present anyway.

In brief:
1. Command **/open**
1. If the skins are already in the cache, go to step 3, otherwise the server downloads them by reaching the Mojang server (status: https://twitter.com/mojangstatus)
1. The menu is shown to the player
1. The client renders the skins: if it already has them in the cache, it shows them immediately, otherwise it downloads them and displays them.

## Slot
Number of the slot in which the created item is to be placed.<br>
Naturally, the slot cannot exceed the size of the menu. So, for example, if you have an inventory of 1 line you cannot use a slot number greater than 8.
<br><br>
![Slot numbering](https://i.imgur.com/VSnqa1h.png)