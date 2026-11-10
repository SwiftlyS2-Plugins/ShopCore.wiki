# Shop_Flags

Items that give the player a permission while equipped — `swiftly.slot` in the default item. **Kind: equipable.**

---

## Permissions

- Every 5 seconds each player gets the `GrantedPermission` of every flag item they have equipped, and loses the ones unequipped or expired since.
- Several flags can be equipped at once.
- The permissions last only while the player is on the server; they are removed on disconnect, and from everyone when the module unloads.
- With `RequiredPermission` set, buying needs it: `You need [<permission>] to purchase <item>.`
- **Preview item** shows but does nothing.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/flags_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Permissions/Flags"
    },
    "Items": [
      {
        "Id": "flag_slot_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.slot.name",
        "GrantedPermission": "swiftly.slot",
        "RequiredPermission": "",
        "Price": 2500,
        "SellPrice": 1250,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Permissions/Flags"` | Shop category — [Items](Items#categories) |

### Items

Every common field — [Items](Items#item-fields). A `DisplayNameKey` gets the duration as `{0}`, such as `1h`, except on a `Permanent` item.

| Field | Default | Description |
|-------|---------|-------------|
| `GrantedPermission` | — | Permission given while the item is equipped |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| A flag item is missing from **Buy**, with no warning | `Price` `0`, an empty `GrantedPermission`, `Type` `Consumable`, or a `Temporary` item without `DurationSeconds` | Fix the item. Shop_Flags skips a bad item silently |
| The permission arrives a few seconds late | It is synced every 5 seconds | Expected |
| The permission stays after unequipping, for a few seconds | Same | Expected |
