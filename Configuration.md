###### Head
Skins are downloaded from both the server and the client: when creating menus (when executing the **/open** command) skins are downloaded from the server (in a method that does not freeze/delay the server and generally takes a fraction of a second). Once downloaded, the menu is shown to the player.
Subsequently, these skins must also be downloaded from the client for rendering. This operation takes a variable amount of time depending on the number of heads in the menu but generally takes less than 1 second and does not cause lag in the client (the player can click on a head even if it has not yet displayed the skin).

Skin textures are not downloaded every time but remain in the server cache for 60 minutes after the last use, after which they must be downloaded again. This means that if the same head (same owner!) is used several times it will remain in the cache reducing the time it takes for the menu to be displayed. The time that the client keeps downloaded skins in memory is not known, but a kind of cache is present anyway.

In brief:
1. Command **/open**
1. If the skins are already in the cache, go to step 3, otherwise the server downloads them by reaching the Mojang server (status: https://twitter.com/mojangstatus)
1. The menu is shown to the player
1. The client renders the skins: if it already has them in the cache, it shows them immediately, otherwise it downloads them and displays them.