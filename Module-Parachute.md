# Shop_Parachute

Hold **E** while falling to glide down. **Kind: equipable.**

---

## Gliding

- Hold **E** in the air while falling. Let go, land or start rising, and you fall normally again.
- While you glide, gravity is `GravityScale` times normal, and a faster fall slows by `FallDecrease` every 0.05 s until it reaches `FallSpeed`. With `Linear` on, it then stays there.
- With `DisableWhenCarryingHostage` on, a player carrying a hostage can't glide.
- `Model` shows a prop on you while you glide. Shop_Parachute doesn't precache it, so it must be a model something else precaches.
- One parachute at a time. **Preview item**: 10 s of parachute.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/parachute_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Movement/Parachute",
      "DefaultFallSpeed": 85,
      "DefaultLinear": true,
      "DefaultFallDecrease": 15,
      "DefaultGravityScale": 0.1,
      "DefaultModel": "",
      "DisableWhenCarryingHostage": false
    },
    "Items": [
      {
        "Id": "parachute_basic_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.basic.name",
        "Price": 500,
        "SellPrice": 250,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "FallSpeed": 85,
        "FallDecrease": 15,
        "Linear": true,
        "GravityScale": 0.1,
        "Model": "",
        "DisableWhenCarryingHostage": null,
        "RequiredPermission": ""
      },
      {
        "Id": "parachute_premium_weekly",
        "DisplayName": "",
        "DisplayNameKey": "item.premium.name",
        "Price": 1500,
        "SellPrice": 750,
        "DurationSeconds": 604800,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "FallSpeed": 50,
        "FallDecrease": 10,
        "Linear": true,
        "GravityScale": 0.1,
        "Model": "",
        "DisableWhenCarryingHostage": null,
        "RequiredPermission": ""
      },
      {
        "Id": "parachute_permanent",
        "DisplayName": "",
        "DisplayNameKey": "item.permanent.name",
        "Price": 8000,
        "SellPrice": 4000,
        "DurationSeconds": 0,
        "Type": "Permanent",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "FallSpeed": 40,
        "FallDecrease": 5,
        "Linear": true,
        "GravityScale": 0.1,
        "Model": "",
        "DisableWhenCarryingHostage": null,
        "RequiredPermission": ""
      }
    ]
  }
}
```

The `Default…` settings fill in item fields left `null` or empty.

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Movement/Parachute"` | Shop category — [Items](Items#categories) |
| `Settings.DefaultFallSpeed` | `85` | `FallSpeed` for items without one |
| `Settings.DefaultLinear` | `true` | `Linear` for items without one |
| `Settings.DefaultFallDecrease` | `15` | `FallDecrease` for items without one |
| `Settings.DefaultGravityScale` | `0.1` | `GravityScale` for items without one |
| `Settings.DefaultModel` | `""` | `Model` for items without one. `""` = no prop |
| `Settings.DisableWhenCarryingHostage` | `false` | `DisableWhenCarryingHostage` for items without one |

### Items

Every common field — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets the duration as `{0}`, except on a `Permanent` item.

| Field | Default | Description |
|-------|---------|-------------|
| `FallSpeed` | `null` | Fall speed while gliding, in units per second. At least `1` |
| `FallDecrease` | `null` | Speed a faster fall loses every 0.05 s on its way to `FallSpeed`. `0` = `FallSpeed` at once |
| `Linear` | `null` | `true` holds the fall at `FallSpeed`. `false` keeps slowing it by `FallDecrease` |
| `GravityScale` | `null` | Gravity while gliding. `0.01`–`1` |
| `Model` | `""` | Model of the prop shown while gliding |
| `DisableWhenCarryingHostage` | `null` | No gliding while carrying a hostage |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| No parachute prop shows | `Model` is empty, or nothing precaches it | Set `Model` to a model the server precaches |
| Holding **E** does nothing | The item isn't equipped, you aren't falling, or you carry a hostage with `DisableWhenCarryingHostage` on | Equip it and jump from a height |
| "Skipping item '<id>' because parachute items cannot use Type 'Consumable'." | `Type` is `Consumable` | Use `Temporary`, `Permanent` or `Passive` |
