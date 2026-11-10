# Shop_PlayerModels

Player models to buy and wear. **Kind: equipable.**

---

## Setup

Unlike the other modules, Shop_PlayerModels keeps its file in its own folder: `addons/swiftlys2/configs/plugins/Shop_PlayerModels/config.jsonc`.

- The file starts with no items. Until you add some, the module sells two built-in models and logs `PlayerModels config has no items. Using in-memory defaults.` at every load.
- `!reloadmodulesconfig` doesn't reach it. Apply edits with `sw plugins reload Shop_PlayerModels` in the server console, or a restart.

To start from the built-in two, replace `"Items": []` with:

```jsonc
{
  "Main": {
    "Items": [
      {
        "Id": "model_frogman_hourly", "ModelName": "Frogman", "DisplayNameKey": "item.temporary.name",
        "ModelPath": "agents/models/ctm_diver/ctm_diver_variantb.vmdl", "Price": 3500, "SellPrice": 1750, "DurationSeconds": 3600,
        "Type": "Temporary", "Team": "Any", "Enabled": true, "CanBeSold": true
      },
      {
        "Id": "model_fbi_permanent", "ModelName": "FBI", "DisplayNameKey": "item.permanent.name",
        "ModelPath": "agents/models/ctm_fbi/ctm_fbi_varianta.vmdl", "Price": 9000, "SellPrice": 4500, "DurationSeconds": 0,
        "Type": "Permanent", "Team": "Any", "Enabled": true, "CanBeSold": true
      }
    ]
  }
}
```

---

## Models

- The equipped model is put on at every spawn.
- A player with no model equipped gets `DefaultTModel` or `DefaultCtModel` at every spawn, replacing any agent set by another plugin. This can't be turned off.
- Every model in the file is precached when a map loads, so a new one shows after the next map change. A custom model has to reach players' games, such as in a Workshop addon.
- One model at a time. **Preview item**: a glowing copy 75 units in front of you for 8 s, seen by you alone.

---

## Configuration

`addons/swiftlys2/configs/plugins/Shop_PlayerModels/config.jsonc`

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
    "Items": []
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Visuals/Player Models"` | Shop category — [Items](Items#categories) |
| `Settings.DefaultTModel` | `"agents/models/tm_phoenix/tm_phoenix.vmdl"` | Model for T players with none equipped. `""` = this default |
| `Settings.DefaultCtModel` | `"agents/models/ctm_sas/ctm_sas.vmdl"` | Model for CT players with none equipped. `""` = this default |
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
| Players without a model all wear Phoenix or SAS | `DefaultTModel` and `DefaultCtModel` apply at every spawn | Set them to the models everyone should wear, or remove Shop_PlayerModels |
| `PlayerModels config has no items. Using in-memory defaults.` at every start | `Items` is empty | Add items — [Setup](#setup) |
| File edits do nothing | `!reloadmodulesconfig` doesn't reload this module | `sw plugins reload Shop_PlayerModels`, or restart |
| A new model is invisible or shows as an error | Not precached until the next map, or players lack its files | Change map, and get custom models to players |
| "Skipping item '<id>' because ModelPath is empty." | No `ModelPath` | Set one |
