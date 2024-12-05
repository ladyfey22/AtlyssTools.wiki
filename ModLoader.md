## Mod Loader

AtlyssTools provides a mod loader that allows modders to load JSON assets and asset bundles from mods. This allows modders to easily add new content to the game, without needing to extensively use unity or fully decompile the game.

To register a mod, create a normal BepInEx plugin and add the following attribute to your main class:

```csharp
[BepInPlugin("com.example.modname", "Mod Name", "1.0.0")]
[BepInDependency("com.atlyss.atlysstools")]
public class Mod : BaseUnityPlugin
{
    void Awake()
    {
        string ModPath = Paths.PluginPath + "/YourModFolder";
        AtlyssToolsLoader.RegisterMod("modid"); // make modid with something unique, as it will be used to identify your mod for assets
    }
}
```

### Asset Bundles

Asset bundles will be automatically loaded from any asset bundles in your mod's asset folder. Please remember to include any associated manifest files, as this is required for Unity to load the asset bundle.

### Asset References

Assets can be refferenced in your JSON objects. This includes both asset bundle assets, base game assets, or json assets.


To reference an asset, use the following format:

```json
{
  "_skillName": "Restora",
  "_skillDescription": "Whatever you want the new one to have.",
  "_skillIcon": "modid:icon_restora" 
}
```

This would load the asset icon_restora from your mod's asset bundle, with it being at the root of the asset bundle.

This works for both asset bundle assets and json assets. For example, if you wanted to reference a json asset in your mod:
```json
{
  "_skillName": "Restora",
  "_skillDescription": "Whatever",
  "_requiredItem": "modid:ScriptableTradeItem/required_item"
}
```
where required_item is a json asset in your mod's ScriptableTradeItem folder.


Referencing basegame assets is easily done as well. For example, if you wanted to use the base game restora icon:
```json
{
  "_skillName": "My other skill",
  "_skillDescription": "Whatever you want the new one to have.",
  "_skillIcon": "_graphic/_ui/_skillicons/_abIco53"
}
```

In most cases, you don't even need to reference the moid, as AtlyssTools will automatically try to find it for you in the mod directory. However, it is recommended to use the modid to ensure the correct asset is loaded, and for performance reasons.