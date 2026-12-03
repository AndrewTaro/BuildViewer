# Build Viewer
This modification displays the upgrades and captain skills of the player's ship.

If you are an observer in the training room, it shows the composition of the ship at the center of the screen.  
You can simply aim at a player and no other input or lock-on is required.

The mod element can be drag&dropped. You can also click on the arrow to hide/show this viewer.

# Overview
![image](https://github.com/AndrewTaro/BuildViewerPublic/assets/36262823/c4c70df0-e088-4ba5-8a7b-d4102d0aece5)

# Requirements
You must install the following for this mod to work:
- [TTaro Mod Utils](https://github.com/AndrewTaro/TTaroModUtils): the settings of this mod live there.
- [ModForge](https://github.com/AndrewTaro/ModForge): mounts the mod into the battle UI. One copy serves every mod that uses it.

# Install
1. Download a zip.
2. Unzip the archive and you should get `gui`, `PnFMods`, `ModSchemas`, `ForgeBlueprints` folders, and `PnFModsLoader.py`.
3. Move them to `(wows)/bin/(latest_number)/res_mods/`. So the path will look like `res_mods/PnFModsLoader.py`, etc.
4. Done!

> [!IMPORTANT]
> Updating from an older version? Delete `res_mods/gui/unbound2/PnFMods/BuildViewer.unbound` first. The file moved to `gui/unbound2/@ttaro/build_viewer.unbound`, and the old one left in place can break the mod.

