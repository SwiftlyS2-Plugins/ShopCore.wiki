# Shop_VIP

Sells [VIPCore](https://github.com/SwiftlyS2-Plugins/VIPCore) groups. **Kind: one-time** — or equipable, per item, with `IsEquipable`.

---

## Setup

- Install VIPCore first. Without it Shop_VIP registers no items, writes no file and logs `VIPCore API is not available. VIP items cannot be registered yet.`
- Shop_VIP is not in `Modules.zip` — [Building](Building).
- Set `Settings.VipTimeMode` to VIPCore's own `TimeMode`.

---

## Grants

Buying an item gives the player its `Group` in VIPCore: `Granted VIP group <group>.`

| `GrantBehavior` | Does |
|-----------------|------|
| `0` PermanentRecord | VIPCore keeps the group for `ShopDurationHours`, then ends it itself |
| `1` TemporaryGrant | VIPCore keeps the group with no end. Shop_VIP removes it when the item expires or is sold: `Your temporary VIP access has ended.` |

- A `TemporaryGrant` item needs `IsEquipable` on. Off — the default — the item is never tracked, so it never expires and the VIP is permanent. The default `vip.bronze.session` item is set this way.
- A tracked item's expiry is noticed when ShopCore next checks it — when the player opens **Inventory**, for one — and the VIP lasts until then.
- Removal takes away the player's VIP, whichever group it is.
- `BlockWhenHasEqualOrHigherGroup` refuses the purchase while the player's group is this item's `Group`: `You already have <group> VIP access.` A different group doesn't block it.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/vip_items.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "Category": "VIP/Memberships",
      "AllowPurchaseWithoutVipCore": false,
      "VipTimeMode": 0
    },
    "Items": [
      {
        "Id": "vip.bronze.7d", "DisplayName": "Bronze VIP (7 days)", "Group": "Bronze", "Price": 7500, "SellPrice": null,
        "ShopDurationHours": 168, "GrantBehavior": 0, "BlockWhenHasEqualOrHigherGroup": true, "Enabled": true,
        "CanBeSold": false, "AllowPreview": false, "IsEquipable": false
      },
      {
        "Id": "vip.bronze.session", "DisplayName": "Bronze VIP (session)", "Group": "Bronze", "Price": 1200, "SellPrice": null,
        "ShopDurationHours": 6, "GrantBehavior": 1, "BlockWhenHasEqualOrHigherGroup": true, "Enabled": true,
        "CanBeSold": false, "AllowPreview": false, "IsEquipable": false
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.Category` | `"VIP/Memberships"` | Shop category — [Items](Items#categories) |
| `Settings.AllowPurchaseWithoutVipCore` | `false` | No effect |
| `Settings.VipTimeMode` | `0` | VIPCore's `TimeMode`: `0` seconds, `1` minutes, `2` hours, `3` days |

The chat prefix is always ShopCore's.

### Items

| Field | Default | Description |
|-------|---------|-------------|
| `Id` | — | Unique across every module |
| `DisplayName` | `null` | Name in the menus. `null` = `Group` |
| `Group` | — | VIPCore group to give |
| `Price` | — | Credits to buy. A whole number above `0` |
| `SellPrice` | `null` | Credits back on sale, for an equipable item. `null` = the default refund ratio |
| `ShopDurationHours` | `null` | With `PermanentRecord`, how long VIPCore keeps the group. With `IsEquipable`, how long the item lasts |
| `GrantBehavior` | `1` | `0` PermanentRecord, `1` TemporaryGrant — [Grants](#grants) |
| `BlockWhenHasEqualOrHigherGroup` | `true` | Refuse while the player is already in `Group` |
| `Enabled` | `true` | `false` takes it out of **Buy** |
| `CanBeSold` | `false` | Allow selling an equipable item |
| `AllowPreview` | `false` | Show **Preview item**, which does nothing for VIP |
| `IsEquipable` | `false` | Keep the item in **Inventory**, where it expires and can be sold |

VIP items are for every team.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| A `TemporaryGrant` VIP never ends | `IsEquipable` is off, so nothing ever removes it | Turn `IsEquipable` on, or use `PermanentRecord` |
| VIP outlasts the item's time | Expiry is noticed only when ShopCore next checks the item | Ends when the player opens **Inventory**. Use `PermanentRecord` for an exact end |
| A short `PermanentRecord` VIP is permanent | `VipTimeMode` `3` rounds under 24 hours down to 0 days, which VIPCore keeps forever | Use whole days, or a smaller time mode in both plugins |
| VIP lasts the wrong length | `VipTimeMode` doesn't match VIPCore's `TimeMode` | Make them match |
| `VIPCore API is not available. VIP items cannot be registered yet.` | VIPCore isn't installed | Install it |
| "You already have <group> VIP access." | `BlockWhenHasEqualOrHigherGroup`, and the player is in that group | Expected |
