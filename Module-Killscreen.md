# Shop_Killscreen

The healthshot screen effect, for a second, on every kill you make. **Kind: equipable.**

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/killscreen_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Visuals/Kill Screens"
    },
    "Items": [
      {
        "Id": "killscreen_hourly",
        "DisplayNameKey": "item.temporary.name",
        "Price": 1000,
        "SellPrice": 500,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true
      },
      {
        "Id": "killscreen_perm",
        "DisplayNameKey": "item.permanent.name",
        "Price": 5000,
        "SellPrice": 500,
        "DurationSeconds": 0,
        "Type": "Permanent",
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
| `Settings.Category` | `"Visuals/Kill Screens"` | Shop category — [Items](Items#categories) |

### Items

Every common field but `DisplayName` and `RequiredPermission` — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets the duration as `{0}`, except on a `Permanent` item; an empty one names the item `Killscreen`.

---

## Kill screen

- Every kill you make — teammates and bots too — shows the effect.
- One kill screen at a time. **Preview item** shows it once.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "Skipping item '<id>' because killscreen items cannot use Type 'Consumable'." | `Type` is `Consumable` | Use `Temporary`, `Permanent` or `Passive` |
| An item's name reads `en.<key>` | Its `DisplayNameKey` isn't in the module's translations | Use an existing key, or add yours to `resources/translations/` |
