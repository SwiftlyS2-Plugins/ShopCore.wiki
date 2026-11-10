# Shop_HitSounds

A sound each time you hit a player, heard by you alone. **Kind: equipable.**

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/hitsounds_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Sounds/Hit Sounds"
    },
    "Items": [
      {
        "Id": "hitsound_bell_hourly",
        "DisplayName": "",
        "DisplayNameKey": "item.bell.name",
        "SoundPath": "sounds/training/bell_normal.vsnd_c",
        "Price": 1200,
        "SellPrice": 600,
        "DurationSeconds": 3600,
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
| `Settings.Category` | `"Sounds/Hit Sounds"` | Shop category — [Items](Items#categories) |

### Items

Every common field — [Items](Items#item-fields). `Consumable` is refused. A `DisplayNameKey` gets the duration as `{0}`, except on a `Permanent` item.

| Field | Default | Description |
|-------|---------|-------------|
| `SoundPath` | — | Sound file in the player's game, as the console's `play` command takes it |

---

## Hit sounds

- Every hit you land — on teammates and bots too — plays the equipped item's sound to you, at most once every 40 ms.
- The sound comes from the player's own game files. A custom sound has to reach them, such as in a Workshop addon.
- One hit sound at a time. **Preview item** plays it once.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| No sound on hits | `SoundPath` isn't in the player's game | Use a sound the game ships, or get the file to players |
| "Skipping item '<id>' because SoundPath is empty." | No `SoundPath` | Set one |
| "Skipping item '<id>' because hit-sound items cannot use Type 'Consumable'." | `Type` is `Consumable` | Use `Temporary`, `Permanent` or `Passive` |
