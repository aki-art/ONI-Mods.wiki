This feature is currently in beta, and there may be issues. For discussion, [join my Discord](https://discord.gg/NtrdDrQqyX).  
I do plan on making an example add-on next week as well.  

1. Get the MyTextures.zip from here: https://github.com/aki-art/ONI-Mods/releases/tag/v1.1.1.0-truetiles

2. Create a mod  
You just need the mod.yaml and mod-info.yaml from here: https://github.com/Cairath/Oxygen-Not-Included-Modding/wiki/Mod-Structure

Create one more folder called "true_tiles_addon" in your mod.
Place the unzipped contents from MyTextures.zip inside this folder.
![image](https://github.com/user-attachments/assets/a230ca68-f85a-4af3-adee-b39046fbfa09)
![image](https://github.com/user-attachments/assets/12cb6379-76b7-43f2-87c9-0f541a6fc66a)


If requested, i will make a more in depth tutorial on this.

3. Edit the metadata.json with notepad or similar: you can rename your pack here. Make sure the Id here matches the folder name you made. The name can be directly english instead of STRINGS.

4. Now you can edit the textures in the textures folder. in the above github link the raw_textures.zip also has all the textures exposed to you.

5. (Optional) You can upload this mod to the Workshop as any other mod!

The game should now load it for you, you can enable the pack like the others in the Mod menu.

- rawtextures.zip has most of the existing textures in it. You can also use Asset Bundle Extractor on the current mod files to extract them from the workshop mod. 
- You can also use asset bundles if preferred, see metadata and structure of the default packs. Asset Bundles allow you to set the compression type and mip-mapping settings of the textures, which can yield better results, and also load faster on game start.