OUTDATED FOR V1.3, i am editing this right now.

1. Get the MyTextures.zip from here: https://github.com/aki-art/ONI-Mods/releases/tag/v1.1.1.0-truetiles

2. Place the unzipped contents to Documents\Klei\OxygenNotIncluded\mods\tile_texture_packs. 
![image](https://github.com/aki-art/ONI-Mods/assets/31190904/3b6a517b-2dea-4b47-98a0-b2d82b9c0a40)

If you do not see the folder save your mod settings at least once from the Mod Menu, with "Save externally" enabled, which should be on by default. This will generate the folders.

3. Edit the metadata.json with notepad or similar: you can rename your pack here. Make sure the Id here matches the folder name you made. The name can be directly english instead of STRINGS.

4. Now you can edit the textures in the textures folder. in the above github link the raw_textures.zip also has all the textures exposed to you.


The game should now load it for you, you can enable the pack like the others in the Mod menu.

- True Tiles at this time does not load add-on packs from the Workshop, this is a planned feature for the future.
- rawtextures.zip has all the existing textures in it. You can also use Asset Bundle Extractor on the current mod files to extract them from the workshop mod. 
- You can also use asset bundles if preferred, see metadata and structure of the default packs. Asset Bundles allow you to set the compression type and mip-mapping settings of the textures, which can yield better results, and also load faster on game start.