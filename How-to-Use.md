## How to Play
1. Download and install Steam
2. Download and install Source SDK Base Singleplayer 2013 via Steam
3. Set Source SDK Base Singleplayer 2013 to opt into the "upcoming -" beta branch
3. Copy-paste or symlink the "\mod_hl2" folder to "C:\Program Files (x86)\Steam\steamapps\sourcemods"
4. Rename the new folder "FullLife-TheRPG-SDK2013"
5. Restart Steam (the game should appear in the Steam library) and run the game
6. From the advanced settings, enable the developer console--this is necessary to load the maps

## Using the Developer Console
### Map Loading
Use the `map` command to load maps. For example, to load up the main hub, execute `map Hub`.

### Giving Weapons
Use the `give` command to give weapons to the player. For example, `give weapon_pistol2` gives the automatic pistol (CZ-75).

### Spawning Items
Use the `ent_create` command to create entities where the player is looking at. For example, `ent_create item_manacell` creates an `item_manacell` (a cell of mana ammunition).