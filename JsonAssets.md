### JSON Assets

Json assets must be placed in a folder with the same name as that asset's type. For example, if you have a JSON asset for a `ScriptableSkill`, you would place it in `Assets/ScriptableSkill`. Other than this, the JSON asset can be named anything you want.

Replacing a base game `ScriptableObject` is also possible. Just include a JSON asset with the same internal name as the base asset.

For example, replacing the skill restora, you'd make the skill

```json
{
  "_skillName": "Restora",
  "_skillDescription": "Whatever you want the new one to have.",
}
```

I highly recommend basing your JSON asset off of the base game asset (found in the [ScriptableObject Dump](ScriptableObjectDump.md)) to ensure you don't miss any fields.

Looking through these should give you a good idea of what fields are required for each asset type, and what each field does. More documentation will probably be added in the future.

## Asset Replacement Table

| Scriptable Object Type | Internal Name |
|------------------------|---------------|
| ScriptableSkill | _skillName |
| ScriptableStatusCondition | _conditionName |
| ScriptableItem | _itemName |
| ScriptableShopkeep | _shopName |
| ScriptableQuest | _questName |
| ScriptableBaseClass | _className |
| ScriptablePlayerRace | _raceName |
| ScriptableCombatElement | _elementName |
| ScriptableCreep | _creepName |
| ScriptableStatModifier | _modifierTag |

All other scriptable objects will just use the `name` field  for now.