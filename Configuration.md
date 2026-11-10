# Configuration

Created on first start in `addons/swiftlys2/configs/plugins/ShopCore/`:

| File | Holds |
|------|-------|
| `shopcore.jsonc` | The settings on this page |
| `modules/` | One file per module, with its items and settings — [Modules](Modules#configuration) |

- Edits apply on `!shopcorereload` or a restart. **Restart needed** for `Credits.WalletName`.
- A key missing from the file is added with its default at the next start or reload. The file is rewritten without its comments.
- Out-of-range numbers are clamped without a warning. An empty name or command list falls back to its default.

---

## Default file

```jsonc
{
  "Main": {
    "Commands": {
      "RegisterAsRawCommands": true,
      "OpenShopMenu": [ "shop", "store" ],
      "OpenBuyMenu": [ "buy" ],
      "OpenInventoryMenu": [ "inventory", "inv" ],
      "ShowCredits": [ "credits", "balance" ],
      "GiftCredits": [ "giftcredits", "gift" ],
      "Admin": {
        "Permission": "shopcore.admin.credits",
        "GiveCredits": [ "givecredits", "addcredits" ],
        "RemoveCredits": [ "removecredits", "takecredits", "subcredits" ],
        "ReloadCore": [ "shopcorereload", "shopreload" ],
        "ReloadModulesConfig": [ "reloadmodulesconfig", "shopmodulesreload" ],
        "Status": [ "shopcorestatus", "shopstatus" ]
      }
    },
    "Credits": {
      "WalletName": "credits",
      "StartingBalance": 0,
      "GrantStartingBalanceOncePerPlayer": true,
      "NotifyWhenStartingBalanceApplied": true,
      "TimedIncome": {
        "Enabled": false,
        "AmountPerInterval": 0,
        "IntervalSeconds": 300,
        "NotifyPlayers": false
      },
      "Transfer": {
        "Enabled": true,
        "MinimumAmount": 1,
        "AllowSelfTransfer": false,
        "NotifyReceiver": true
      },
      "AdminAdjustments": {
        "NotifyTargetPlayer": true,
        "ClampRemovalToAvailableBalance": true
      }
    },
    "Menus": {
      "FreezePlayerWhileOpen": false,
      "EnableMenuSound": true,
      "MaxVisibleItems": 5,
      "DefaultCommentTranslationKey": "shop.menu.comment"
    },
    "Behavior": {
      "AllowSelling": true,
      "DefaultSellRefundRatio": 0.50,
      "PreviewCooldownSeconds": 3
    },
    "Ledger": {
      "Enabled": true,
      "MaxInMemoryEntries": 2000,
      "Persistence": {
        "Enabled": false,
        "Provider": "sqlite",
        "ConnectionName": "default",
        "ConnectionString": "",
        "AutoSyncStructure": true
      }
    }
  }
}
```

---

## Commands

Every name in a list is a command. Renaming them: [Commands](Commands#renaming-commands).

| Setting | Default | Description |
|---------|---------|-------------|
| `RegisterAsRawCommands` | `true` | Console names without `sw_`: `shop`, not `sw_shop`. Chat takes `!shop` either way |
| `OpenShopMenu` | `["shop", "store"]` | Open the shop — [Menus](Menus) |
| `OpenBuyMenu` | `["buy"]` | Open **Buy** |
| `OpenInventoryMenu` | `["inventory", "inv"]` | Open **Inventory** |
| `ShowCredits` | `["credits", "balance"]` | Show your credits in chat |
| `GiftCredits` | `["giftcredits", "gift"]` | Give credits to another player — [Credits](Credits#gifting) |

### Commands.Admin

| Setting | Default | Description |
|---------|---------|-------------|
| `Permission` | `"shopcore.admin.credits"` | Permission for every command in this section |
| `GiveCredits` | `["givecredits", "addcredits"]` | Give a player credits |
| `RemoveCredits` | `["removecredits", "takecredits", "subcredits"]` | Take credits from a player |
| `ReloadCore` | `["shopcorereload", "shopreload"]` | Reload `shopcore.jsonc` |
| `ReloadModulesConfig` | `["reloadmodulesconfig", "shopmodulesreload"]` | Reload the modules, and with them their files — [Modules](Modules#configuration) |
| `Status` | `["shopcorestatus", "shopstatus"]` | Show dependencies, items, timed income and the ledger |

---

## Credits

Credits are an Economy wallet — [Credits](Credits).

| Setting | Default | Description |
|---------|---------|-------------|
| `WalletName` | `"credits"` | Economy wallet that holds the credits. Restart to apply |
| `StartingBalance` | `0` | Balance a joining player is raised to. `0` = off |
| `GrantStartingBalanceOncePerPlayer` | `true` | Raise it on a player's first join only. `false` = every join and every timed-income payout |
| `NotifyWhenStartingBalanceApplied` | `true` | Tell the player in chat |

### Credits.TimedIncome

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `false` | Pay every player on a timer — [Credits](Credits#timed-income) |
| `AmountPerInterval` | `0` | Credits per payout. `0` = off |
| `IntervalSeconds` | `300` | Seconds between payouts. At least `1` |
| `NotifyPlayers` | `false` | Tell each player in chat at every payout |

### Credits.Transfer

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | Allow `!giftcredits` |
| `MinimumAmount` | `1` | Smallest gift |
| `AllowSelfTransfer` | `false` | Allow a gift to yourself |
| `NotifyReceiver` | `true` | Tell the receiver in chat |

### Credits.AdminAdjustments

| Setting | Default | Description |
|---------|---------|-------------|
| `NotifyTargetPlayer` | `true` | Tell the player when an admin gives or takes credits |
| `ClampRemovalToAvailableBalance` | `true` | `!removecredits` for more than the player has takes all of it. `false` = refuse |

---

## Menus

| Setting | Default | Description |
|---------|---------|-------------|
| `FreezePlayerWhileOpen` | `false` | Players can't move while a shop menu is open |
| `EnableMenuSound` | `true` | `false` silences the select sound. Scroll and close sounds are SwiftlyS2's — [Menus](Menus#keys) |
| `MaxVisibleItems` | `5` | Rows per page. `1`–`5`; anything else = `5` |
| `DefaultCommentTranslationKey` | `"shop.menu.comment"` | Translation shown under a row with no hint of its own |

---

## Behavior

| Setting | Default | Description |
|---------|---------|-------------|
| `AllowSelling` | `true` | `false` turns selling off for every item |
| `DefaultSellRefundRatio` | `0.50` | Share of `Price` refunded for an item with no `SellPrice`. `0`–`1` — [Items](Items#selling) |
| `PreviewCooldownSeconds` | `3` | Seconds between one player's previews. `0` = none |

---

## Ledger

A record of every purchase, sale and credit change made through ShopCore — [Storage](Storage#ledger).

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | `false` keeps the ledger in memory, even with `Persistence.Enabled` on |
| `MaxInMemoryEntries` | `2000` | Entries kept in memory. At least `100` |

### Ledger.Persistence

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `false` | Store the ledger in a database |
| `Provider` | `"sqlite"` | `sqlite`, `mysql` or `mariadb`, or `auto` = the driver of `ConnectionName` |
| `ConnectionName` | `"default"` | Connection in SwiftlyS2's `configs/database.jsonc`, used while `ConnectionString` is empty |
| `ConnectionString` | `""` | A connection of your own — [Storage](Storage#connections) |
| `AutoSyncStructure` | `true` | Create and update the `shopcore_ledger` table |
