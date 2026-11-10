# Shop_VIP

Sells [VIPCore](https://github.com/SwiftlyS2-Plugins/VIPCore) groups. **Kind: one-time** — or equipable, per item, with `IsEquipable`.

---

## Setup

- Install VIPCore first. Without it Shop_VIP registers no items, writes no file and logs `VIPCore API is not available. VIP items cannot be registered yet.`
- Set `Settings.VipTimeMode` to VIPCore's own `TimeMode`.

---

## Grants

Buying an item gives the player its `Group` in VIPCore for `ShopDurationHours`, or permanently without one: `Granted VIP group <group>.` VIPCore ends the group itself.

| `GrantBehavior` | Selling the item |
|-----------------|------------------|
| `0` PermanentRecord | Leaves the group |
| `1` TemporaryGrant | Takes the group back: `Your temporary VIP access has ended.` |

- VIPCore counts in `VipTimeMode` units, so a length that isn't a whole number of them is rounded up — 6 hours in days mode is 1 day — and logged at load.
- Taking a group back removes all of the player's VIP on the server, so it is skipped while another group is active.
- Purchases are refused until VIPCore has loaded: `VIP system is not available right now.`
- `BlockWhenHasEqualOrHigherGroup` refuses the purchase while the player's group is this item's `Group`: `You already have <group> VIP access.` A different group doesn't block it.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/vip_items.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "Category": "VIP/Memberships",
      "VipTimeMode": 0
    },
    "Items": [
      {
        "Id": "vip.bronze.7d",
        "DisplayName": "Bronze VIP (7 days)",
        "Group": "Bronze",
        "Price": 7500,
        "SellPrice": null,
        "ShopDurationHours": 168,
        "GrantBehavior": 0,
        "BlockWhenHasEqualOrHigherGroup": true,
        "Enabled": true,
        "CanBeSold": false,
        "AllowPreview": false,
        "IsEquipable": false
      },
      {
        "Id": "vip.bronze.session",
        "DisplayName": "Bronze VIP (session)",
        "Group": "Bronze",
        "Price": 1200,
        "SellPrice": null,
        "ShopDurationHours": 6,
        "GrantBehavior": 1,
        "BlockWhenHasEqualOrHigherGroup": true,
        "Enabled": true,
        "CanBeSold": false,
        "AllowPreview": false,
        "IsEquipable": false
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.Category` | `"VIP/Memberships"` | Shop category — [Items](Items#categories) |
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
| `ShopDurationHours` | `null` | How long the group lasts, and an equipable item with it. `null` = permanent |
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
| "[Shop_VIP] Item '<id>' lasts <hours> h, which VipTimeMode <mode> can't express exactly, so VIPCore grants <time>." | The length isn't a whole number of `VipTimeMode` units, so it was rounded up | Use whole units, or a smaller time mode in both plugins |
| VIP lasts the wrong length | `VipTimeMode` doesn't match VIPCore's `TimeMode` | Make them match |
| Selling a `TemporaryGrant` item left the VIP | Another group was active, so the group wasn't taken back | Expected. It ends at its own time |
| `VIPCore API is not available. VIP items cannot be registered yet.` | VIPCore isn't installed | Install it |
| "VIP system is not available right now." | VIPCore hasn't finished loading | Check VIPCore's own startup errors |
| "You already have <group> VIP access." | `BlockWhenHasEqualOrHigherGroup`, and the player is in that group | Expected |
