## Asset Only Mods

Asset only mods are mods that do not require any code to be loaded. They can be loaded by simply placing the folder of assets in the game's mods folder. This is useful for mods that only contain assets, such as new sprites or scriptable objects. 

The only requirement is to have an AtlyssTools.json file in the root of the mod folder. This file should contain the following fields:

```json
{
    "ModId": "atlysstoolsexample",
    "ModName": "Atlyss Tools Example Mod",
    "Version": "1.0.0",
    "Author": "ladyfey22",
    "Description": "An example mod for Atlyss Tools",
    "AtlasVersion": "1.0.0"
}
```

Otherwise, just have all the assets in the Assets folder as you would normally.

For an example, refer to
[Atlyss Tools Example Mod](https://github.com/ladyfey22/AtlyssToolsExampleMod)
which adds a skill to sally's shop.