# Shop_Tracers

A beam from you to every bullet impact, seen by everyone. **Kind: equipable.**

---

## Tracers

- Each impact of your bullets draws a beam to it from `OriginZOffset` units above your feet. It lasts `LifeSeconds`, narrowing from `StartWidth` to `EndWidth`.
- At most one beam per `MinDrawIntervalSeconds`, and `PoolSizePerPlayer` of yours on screen at once.
- `Color` is a colour name such as `Red`, a `#RRGGBB` value, `Team` — yellow for T, blue for CT — or `Random`, a new colour each shot.
- One tracer at a time. **Preview item**: 12 s of tracers.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/tracers_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Visuals/Tracers",
      "MinDrawIntervalSeconds": 0.075,
      "PoolSizePerPlayer": 6,
      "DefaultLifeSeconds": 0.3,
      "DefaultStartWidth": 1,
      "DefaultEndWidth": 0.5,
      "DefaultOriginZOffset": 57
    },
    "Items": [
      {
        "Id": "red_tracer_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.temporary.name",
        "Color": "Red",
        "ColorDisplayName": "Red",
        "Price": 1250,
        "SellPrice": 625,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "LifeSeconds": null,
        "StartWidth": null,
        "EndWidth": null,
        "OriginZOffset": null,
        "RequiredPermission": ""
      },
      {
        "Id": "green_tracer_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.temporary.name",
        "Color": "Green",
        "ColorDisplayName": "Green",
        "Price": 1250,
        "SellPrice": 625,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "LifeSeconds": null,
        "StartWidth": null,
        "EndWidth": null,
        "OriginZOffset": null,
        "RequiredPermission": ""
      },
      {
        "Id": "team_tracer_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.temporary.name",
        "Color": "Team",
        "ColorDisplayName": "Team",
        "Price": 2000,
        "SellPrice": 1000,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "LifeSeconds": null,
        "StartWidth": null,
        "EndWidth": null,
        "OriginZOffset": null,
        "RequiredPermission": ""
      },
      {
        "Id": "random_tracer_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.temporary.name",
        "Color": "Random",
        "ColorDisplayName": "Random",
        "Price": 2500,
        "SellPrice": 1250,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "LifeSeconds": null,
        "StartWidth": null,
        "EndWidth": null,
        "OriginZOffset": null,
        "RequiredPermission": ""
      }
    ]
  }
}
```

The `Default…` settings fill in item fields left `null`.

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Visuals/Tracers"` | Shop category — [Items](Items#categories) |
| `Settings.MinDrawIntervalSeconds` | `0.075` | Shortest gap between one player's beams |
| `Settings.PoolSizePerPlayer` | `6` | One player's beams on screen at once |
| `Settings.DefaultLifeSeconds` | `0.3` | `LifeSeconds` for items without one |
| `Settings.DefaultStartWidth` | `1` | `StartWidth` for items without one |
| `Settings.DefaultEndWidth` | `0.5` | `EndWidth` for items without one |
| `Settings.DefaultOriginZOffset` | `57` | `OriginZOffset` for items without one |

### Items

Every common field — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets `ColorDisplayName` as `{0}` and the duration as `{1}`, except on a `Permanent` item.

| Field | Default | Description |
|-------|---------|-------------|
| `Color` | `"White"` | Colour name, `#RRGGBB`, `Team` or `Random` |
| `ColorDisplayName` | `""` | The colour's name, for the item's name. `""` = `Color` |
| `LifeSeconds` | `null` | Seconds a beam lasts |
| `StartWidth` | `null` | Beam width at your end |
| `EndWidth` | `null` | Beam width at the impact |
| `OriginZOffset` | `null` | Height the beam starts at, above your feet |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "Skipping item '<id>' because Color '<color>' is invalid." | Not a colour name, `#RRGGBB`, `Team` or `Random` | Fix `Color` |
| Some shots draw no beam | Shots closer together than `MinDrawIntervalSeconds` | Lower it |
