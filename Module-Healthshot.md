# Shop_Healthshot

Healthshots: one at purchase, or one at every round start while the item is equipped. **Kind: one-time, equipable.**

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/healthshot_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Healings",
      "WeaponDesignerName": "weapon_healthshot"
    },
    "Items": [
      {
        "Id": "healthshot_instant",
        "DisplayName": "Healthshot (Instant)",
        "DisplayNameKey": "item.instant.name",
        "Price": 150,
        "SellPrice": null,
        "DurationSeconds": 0,
        "Type": "Consumable",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": false,
        "GrantMode": "OnPurchase"
      },
      {
        "Id": "healthshot_hourly",
        "DisplayName": "Healthshot (1 Hour)",
        "DisplayNameKey": "item.hourly.name",
        "Price": 800,
        "SellPrice": 400,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "GrantMode": "RoundStartIfEquipped"
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Healings"` | Shop category — [Items](Items#categories) |
| `Settings.WeaponDesignerName` | `"weapon_healthshot"` | Item handed out |

### Items

Every common field but `RequiredPermission` — [Items](Items#item-fields).

| Field | Default | Description |
|-------|---------|-------------|
| `GrantMode` | `"OnPurchase"` | `OnPurchase`: one healthshot at purchase. `RoundStartIfEquipped`: one at every round start while equipped |
| `Type` | `"Consumable"` | `Consumable` suits `OnPurchase`. `RoundStartIfEquipped` needs any other type |

---

## Grants

- `OnPurchase` gives the healthshot at once, to a living player only.
- `RoundStartIfEquipped` gives every living player one healthshot per such item they have equipped, a quarter-second after each round starts.
- **Preview item** describes the item in chat.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| An instant healthshot bought while dead never arrived | `OnPurchase` gives only to a living player; the price is still taken | Expected |
| No healthshot at round start | The item isn't equipped, or has expired | Equip it in **Inventory** |
| "Skipping item '<id>' because GrantMode 'RoundStartIfEquipped' requires a non-consumable Type." | `Type` is `Consumable` | Use `Temporary`, `Permanent` or `Passive` |
| "Skipping item '<id>' because Price must be greater than 0." | `Price` is `0` | Give it a price |
