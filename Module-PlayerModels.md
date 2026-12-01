# Shop_PlayerModels

Player models to buy and wear. **Kind: equipable.**

---

## Models

- The equipped model is put on at every spawn and replaces a WeaponSkins agent.
- A model applies only while the player is on its item's `Team`. On the other team the player keeps the spawn model, or any agent set by another plugin.
- A player with no model for their team keeps the model they spawned with. Unequipping, selling or expiry of a model for the player's current team puts on `DefaultTModel` or `DefaultCtModel` straight away; a model for the other team changes nothing until the player is on that team.
- Every model in the file is precached when a map loads, so a new one shows after the next map change. A custom model has to reach players' games, such as in a Workshop addon.
- One model per team: a `T` model and a `CT` model can be equipped together, and an `Any` model replaces both. **Preview item**: a glowing copy 75 units in front of you for 8 s, seen by you alone.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/playermodels_config.jsonc`. An older `configs/plugins/Shop_PlayerModels/config.jsonc` is moved into it on the first start and renamed `config.jsonc.migrated`.

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Visuals/Player Models",
      "DefaultTModel": "agents/models/tm_phoenix/tm_phoenix.vmdl",
      "DefaultCtModel": "agents/models/ctm_sas/ctm_sas.vmdl",
      "RotatePreviewModel": true
    },
    "Items": [
      {
        "Id": "model_frogman_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.temporary.name",
        "ModelName": "Frogman",
        "ModelPath": "agents/models/ctm_diver/ctm_diver_variantb.vmdl",
        "Price": 3500,
        "SellPrice": 1750,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "RequiredPermission": ""
      },
      {
        "Id": "model_fbi_permanent",
        "DisplayName": "",
        "DisplayNameKey": "item.permanent.name",
        "ModelName": "FBI",
        "ModelPath": "agents/models/ctm_fbi/ctm_fbi_varianta.vmdl",
        "Price": 9000,
        "SellPrice": 4500,
        "DurationSeconds": 0,
        "Type": "Permanent",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "RequiredPermission": ""
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Visuals/Player Models"` | Shop category — [Items](Items#categories) |
| `Settings.DefaultTModel` | `"agents/models/tm_phoenix/tm_phoenix.vmdl"` | Model put on a T player whose model is unequipped, sold or expired, and on a module unload. `""` = this default |
| `Settings.DefaultCtModel` | `"agents/models/ctm_sas/ctm_sas.vmdl"` | Model put on a CT player whose model is unequipped, sold or expired, and on a module unload. `""` = this default |
| `Settings.RotatePreviewModel` | `true` | The preview model turns |

### Items

Every common field — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets `ModelName` as `{0}` and the duration as `{1}`, except on a `Permanent` item.

| Field | Default | Description |
|-------|---------|-------------|
| `ModelName` | `""` | Model's name for `DisplayNameKey`, and the item's name when `DisplayName` and `DisplayNameKey` are empty |
| `ModelPath` | — | The `.vmdl` to wear |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| A player's model doesn't show on one team | The item's `Team` is the other team | Equip a model for that team, or set the item's `Team` to `Any` |
| A new model is invisible or shows as an error | Not precached until the next map, or players lack its files | Change map, and get custom models to players |
| "Skipping item '<id>' because ModelPath is empty." | No `ModelPath` | Set one |
| "Could not move the Shop_PlayerModels config from '<path>'. Copy its items into configs/plugins/ShopCore/modules/playermodels_config.jsonc, then delete it." | The old file isn't valid JSON | Copy its items over by hand, then delete the old file |
