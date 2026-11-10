# Shop_SmokeColor

Coloured smoke from your smoke grenades. **Kind: equipable.**

---

## Smoke colours

- Every smoke grenade you throw while an item is equipped smokes in its colour.
- One colour at a time. **Preview item**: the smokes you throw in the next 15 s, unless you already have a colour equipped.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/smokecolor_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Visuals/Smoke Colors"
    },
    "Items": [
      {
        "Id": "red_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Red",
        "Color": [ 255, 0, 0 ]
      },
      {
        "Id": "blue_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Blue",
        "Color": [ 0, 120, 255 ]
      },
      {
        "Id": "green_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Green",
        "Color": [ 0, 200, 80 ]
      },
      {
        "Id": "yellow_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Yellow",
        "Color": [ 255, 215, 0 ]
      },
      {
        "Id": "purple_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Purple",
        "Color": [ 155, 89, 182 ]
      },
      {
        "Id": "cyan_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Cyan",
        "Color": [ 0, 255, 255 ]
      },
      {
        "Id": "orange_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Orange",
        "Color": [ 255, 140, 0 ]
      },
      {
        "Id": "pink_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "Pink",
        "Color": [ 255, 105, 180 ]
      },
      {
        "Id": "white_smoke_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 450,
        "SellPrice": 225,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "ColorName": "White",
        "Color": [ 255, 255, 255 ]
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Visuals/Smoke Colors"` | Shop category — [Items](Items#categories) |

### Items

Every common field but `DisplayName` and `RequiredPermission` — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets `ColorName` as `{0}` and the duration as `{1}`, except on a `Permanent` item; an empty one names the item `<ColorName> Smoke`.

| Field | Default | Description |
|-------|---------|-------------|
| `ColorName` | `"Red"` | The colour's name, for the item's name |
| `Color` | `[]` | Red, green and blue, `0`–`255` each: `[ 255, 0, 0 ]` |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "Skipping item '<id>' because Color must contain at least 3 integer values (R,G,B)." | `Color` has fewer than three numbers | Give it three |
| "Skipping item '<id>' because smoke color items cannot use Type 'Consumable'." | `Type` is `Consumable` | Use `Temporary`, `Permanent` or `Passive` |
