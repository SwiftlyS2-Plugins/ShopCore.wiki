# Commands

Chat: `!shop` (or `/shop`). Console: `shop` — `sw_shop` when `Commands.RegisterAsRawCommands` is `false`. Every name is set in `shopcore.jsonc` — [Renaming commands](#renaming-commands).

---

## Player commands

| Command | Aliases | Description |
|---------|---------|-------------|
| `!shop` | `!store` | Open the shop — [Menus](Menus) |
| `!buy` | — | Open **Buy** |
| `!inventory` | `!inv` | Open **Inventory** |
| `!credits` | `!balance` | Your credits, in chat |
| `!giftcredits <target> <amount>` | `!gift` | Give some of your credits to another player — [Credits](Credits#gifting) |

These work in-game only.

---

## Admin commands

Permission: `shopcore.admin.credits`, set by `Commands.Admin.Permission`.

| Command | Aliases | Description |
|---------|---------|-------------|
| `!givecredits <target> <amount>` | `!addcredits` | Give a player credits |
| `!removecredits <target> <amount>` | `!takecredits`, `!subcredits` | Take credits from a player — [Credits](Credits#admin-adjustments) |
| `!shopcorereload` | `!shopreload` | Reload `shopcore.jsonc` |
| `!reloadmodulesconfig` | `!shopmodulesreload` | Reload every module, and with it its file — [Modules](Modules#configuration) |
| `!shopcorestatus` | `!shopstatus` | Dependencies, wallet, items, players, timed income and ledger |

These also run from the server console.

| Target | Example |
|--------|---------|
| Name, or part of one | `!givecredits kestrel 500` |
| SteamID64 | `!givecredits 76561198000000000 500` |
| Slot number, from the console | `givecredits 3 500` |
| `#` and a userid, in chat | `!givecredits #3 500` |
| `@me`, `@aim`, in chat | `!givecredits @aim 500` |

- The target must be on the server. Bots are never targets.
- In chat, part of a name picks the first player it matches. From the console it must match exactly one.
- `<amount>` is a whole number above `0`.

`!giftcredits` takes the same targets.

---

## Module commands

| Command | Aliases | Permission | Description | Module |
|---------|---------|------------|-------------|--------|
| `!coinflip <amount>` | `!cf` | None | Bet credits on a coin toss | [Shop_Coinflip](Module-Coinflip) |
| `!cw_debug` | — | `shopcore.admin.debug` | Log the module's items and every live player's weapons to the server console | [Shop_CustomWeapon](Module-CustomWeapon) |

Shop_Coinflip's names and permission are in its own file. The other modules have no commands.

---

## Renaming commands

`Commands` in `shopcore.jsonc`. Apply with `!shopcorereload`.

```jsonc
{
  "Main": {
    "Commands": {
      "OpenShopMenu": [ "shop", "store", "market" ]
    }
  }
}
```

Adds `!market` and keeps `!shop` and `!store`.

| To | Do |
|----|----|
| Rename | Change the name in its list |
| Add an alias | Add a name to the list. Every name works the same |
| Remove an alias | Delete it from the list |
| Remove a command | Not possible — an empty list restores the defaults. Rename it to something nobody types |
| Change the admin permission | Set `Admin.Permission`. Every admin command shares it |

A name another plugin already registered is skipped, with a warning: `Cannot register command '<name>' because it is already registered.`
