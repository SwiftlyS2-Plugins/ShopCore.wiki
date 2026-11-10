# Shop_DecoyTeleport

A decoy grenade that teleports you to where it lands. **Kind: one-time** — bought for the round you are in, never kept.

---

## Using it

1. Buy **Decoy Teleport** while alive. You get a decoy, armed.
2. Throw it. When it lands and starts firing, you are teleported to it, `TeleportZOffset` units up.
3. You can't buy another for `DecoyCooldown` seconds.

- The arming ends at round start, on death — with a message — and on disconnect. A decoy thrown after that is an ordinary one, and the price isn't refunded.
- Any decoy you throw while armed teleports you.
- One armed decoy at a time.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/decoy_teleport_config.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Abilities",
      "DecoyCooldown": 30,
      "TeleportZOffset": 8
    },
    "Decoy": {
      "Id": "decoy_teleport",
      "Price": 3000,
      "SellPrice": null,
      "DurationSeconds": 0,
      "Type": "Consumable",
      "Team": "Any",
      "Enabled": true,
      "CanBeSold": false
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Abilities"` | Shop category — [Items](Items#categories) |
| `Settings.DecoyCooldown` | `30` | Seconds after a teleport before the next purchase. `0` = none |
| `Settings.TeleportZOffset` | `8` | Units above the decoy you land |
| `Decoy.Id` | `"decoy_teleport"` | The item's id |
| `Decoy.Price` | `3000` | Price |
| `Decoy.Team` | `"Any"` | `Any`, `T` or `CT` |
| `Decoy.Enabled` | `true` | `false` takes it out of **Buy** |

`Decoy.SellPrice`, `DurationSeconds`, `Type` and `CanBeSold` have no effect: the decoy is always a one-time purchase that can't be sold. Its name is `item.name` in the module's translations.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "You must be alive to buy decoy teleport." | Bought while dead | Expected |
| "Decoy teleport is on cooldown for <n>s." | `DecoyCooldown` since your last teleport | Expected |
| A decoy bought last round doesn't teleport | Arming ends at round start | Throw it in the round you buy it |
| "Failed to give decoy grenade." | The game didn't hand over the decoy; the price is still taken | Expected |
