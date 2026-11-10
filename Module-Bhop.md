# Shop_Bhop

Auto-bunnyhop while the item is equipped and you are alive, with an optional speed cap. **Kind: equipable.**

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/bhop_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Movement/Bhop"
    },
    "Items": [
      {
        "Id": "bhop_fullspeed_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.fullspeed.name",
        "Price": 2500,
        "SellPrice": 1250,
        "DurationSeconds": 3600,
        "MaxSpeed": 0,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "RequiredPermission": ""
      },
      {
        "Id": "bhop_limited_350_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.limited350.name",
        "Price": 2000,
        "SellPrice": 1000,
        "DurationSeconds": 3600,
        "MaxSpeed": 350,
        "Type": "Temporary",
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
| `Settings.Category` | `"Movement/Bhop"` | Shop category — [Items](Items#categories) |

### Items

Every common field — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets the duration as `{0}`, except on a `Permanent` item.

| Field | Default | Description |
|-------|---------|-------------|
| `MaxSpeed` | `0` | Top horizontal speed while bhopping, in units per second. `0` = no cap |

---

## Bhop

- Holding jump bhops for you while the item is equipped. One bhop item at a time.
- `MaxSpeed` is enforced every tick while bhop is on.
- Shop_Bhop sets `sv_enablebunnyhopping` and `sv_autobunnyhopping` itself: on while any player has bhop, off when nobody has, whatever the server config says.
- **Preview item**: 8 s of bhop, once per 12 s per player.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Bhop is off for everyone since installing | Shop_Bhop turns the bhop convars off while nobody has bhop equipped | Don't run it on a server where everyone should bhop |
| "Skipping item '<id>' because bhop items cannot use Type 'Consumable'." | `Type` is `Consumable` | Use `Temporary`, `Permanent` or `Passive` |
| "Skipping item '<id>' because Temporary items require DurationSeconds > 0." | A `Temporary` item with `DurationSeconds` `0` | Set a duration, or make it `Permanent` |
| "Please wait <n>s before previewing bhop again." | The module's own 12 s preview limit | Expected |
| "You need permission <permission> to buy <item>." | The item's `RequiredPermission` | Expected |
