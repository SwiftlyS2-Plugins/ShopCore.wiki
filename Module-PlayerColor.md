# Shop_PlayerColor

Colours your player model, or cycles it through random colours. **Kind: equipable.**

---

## Colours

- `Color` is a colour name such as `Red` or `HotPink`, a `#RRGGBB` value, or `Rainbow`.
- `Rainbow` changes to a random colour every `RainbowUpdateIntervalSeconds`.
- The colour is applied at spawn and whenever the item changes. A player with no colour equipped is reset to white at every spawn.
- One colour at a time. **Preview item**: 8 s of the colour.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/playercolor_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Visuals/Player Colors",
      "DefaultRainbowUpdateIntervalSeconds": 0.5
    },
    "Items": [
      {
        "Id": "player_color_red_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.color.name",
        "Price": 700,
        "SellPrice": 350,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "Color": "Red",
        "RainbowUpdateIntervalSeconds": null,
        "RequiredPermission": ""
      },
      {
        "Id": "player_color_blue_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.color.name",
        "Price": 700,
        "SellPrice": 350,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "Color": "Blue",
        "RainbowUpdateIntervalSeconds": null,
        "RequiredPermission": ""
      },
      {
        "Id": "player_color_green_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.color.name",
        "Price": 700,
        "SellPrice": 350,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "Color": "Green",
        "RainbowUpdateIntervalSeconds": null,
        "RequiredPermission": ""
      },
      {
        "Id": "player_color_rainbow_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.rainbow.name",
        "Price": 1500,
        "SellPrice": 750,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "Color": "Rainbow",
        "RainbowUpdateIntervalSeconds": null,
        "RequiredPermission": ""
      },
      {
        "Id": "player_color_purple_permanent",
        "DisplayName": "",
        "DisplayNameKey": "item.permanent.name",
        "Price": 8000,
        "SellPrice": 4000,
        "DurationSeconds": 0,
        "Type": "Permanent",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "Color": "Purple",
        "RainbowUpdateIntervalSeconds": null,
        "RequiredPermission": ""
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Visuals/Player Colors"` | Shop category — [Items](Items#categories) |
| `Settings.DefaultRainbowUpdateIntervalSeconds` | `0.5` | `RainbowUpdateIntervalSeconds` for items without one. Below `0.05` = `0.5` |

### Items

Every common field — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets `Color` as `{0}` and the duration as `{1}`; a rainbow item gets the duration as `{0}`, and a `Permanent` item no duration.

| Field | Default | Description |
|-------|---------|-------------|
| `Color` | `"White"` | Colour name, `#RRGGBB` or `Rainbow` |
| `RainbowUpdateIntervalSeconds` | `null` | Seconds between rainbow colours. At least `0.05` |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "Skipping item '<id>' because Color '<color>' is invalid." | Not a colour name, `#RRGGBB` or `Rainbow` | Fix `Color` |
| Another plugin's player colour disappears at spawn | Shop_PlayerColor resets players with no colour equipped to white | Run one colouring plugin |
