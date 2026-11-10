# Troubleshooting

Module problems are on each module's page. ShopCore logs warnings and errors to the server console, and `!shopstatus` shows what it has loaded.

---

## Startup

| Problem | Cause | Solution |
|---------|-------|----------|
| `ShopCore dependencies are missing or incompatible` at startup, and no shop command works | Cookies or Economy isn't installed, or didn't load. The line ends with `HasSharedInterface(Cookies)=…` and `HasSharedInterface(Economy)=…` | Install the one that reads `False` — [Installation](Installation) |
| `ShopCore config schema updated with missing default keys.` | `shopcore.jsonc` lacked a setting, which has been added | Expected. The file loses its comments |
| Config edits are ignored | Not reloaded yet, or the wrong copy was edited | Run `!shopcorereload`. The file is `addons/swiftlys2/configs/plugins/ShopCore/shopcore.jsonc` |
| Credits stop working after changing `Credits.WalletName` | Economy learns the new wallet only at startup | Restart |

---

## Credits

| Problem | Cause | Solution |
|---------|-------|----------|
| No starting balance | `StartingBalance` is `0`, the player already had it once, or their balance was higher | Expected — [Credits](Credits#starting-balance) |
| Timed income pays nothing | `TimedIncome.Enabled` is off, or `AmountPerInterval` is `0` | Set both |
| `Target <name> was not found.` | The target isn't on the server, is a bot, or no name matches | Use a SteamID64 or `#userid` |
| `!givecredits` went to the wrong player | In chat, part of a name picks the first player it matches | Use more of the name, a `#userid` or a SteamID64 |
| `Invalid credits amount: <amount>. Use a positive whole number.` | The amount isn't a whole number above `0` | Fix the amount |
| `Cannot remove that much from <name>. Current balance: <n>.` | `ClampRemovalToAvailableBalance` is off | Remove less, or turn it on |
| Balances differ between servers | They use different Economy databases | Point them at one — [Storage](Storage#credits) |

---

## Buying and selling

| Problem | Cause | Solution |
|---------|-------|----------|
| `Item <name> has an invalid amount for this economy.` | `Price` is `0` or not a whole number; on a sale, a refund of `0` | Give it a whole-number price, or a `SellPrice` |
| An item is missing from **Buy** | `Enabled` is `false`, it is for the other team, or its module skipped it — the console says why | Check the module's lines in the console at load |
| `Your team cannot use <item>.` | The item is for the other team; a spectator gets this for any `T` or `CT` item | Expected |
| `You already own <item>.` | It is in the player's **Inventory** | Equip it there |
| A bought item isn't in **Inventory** | It is a one-time purchase, or it has expired | Expected — [Items](Items#types) |
| An item expired while the player was offline | Durations run in real time from purchase | Expected — [Items](Items#durations) |
| Players lost an item after a config edit | Its `Id` changed | Change it back; owners get it back |
| **This item cannot be sold** | `Behavior.AllowSelling` or the item's `CanBeSold` is off | Expected |
| **Preview item** does nothing | The module has no preview — [Items](Items#previews) | Expected |
| `No preview is available for <item>.` | No installed module offers previews | Expected |
| Item names read `en.<key>` | The item's `DisplayNameKey` isn't in the module's translations | Fix the key, or empty it and set `DisplayName` |

---

## Menus

| Problem | Cause | Solution |
|---------|-------|----------|
| Menu keys ignore my config | Keys are SwiftlyS2's, set in `configs/menus/menus.jsonc` | See [Menus](Menus#keys) |
| Players can't move with the shop open | `Menus.FreezePlayerWhileOpen` is `true` | Expected |
| A category shows its raw name | ShopCore's translations have no key for it | Add `shop.menu.category.<name>` — [Items](Items#categories) |
| Never more than 5 rows a page | `MaxVisibleItems` above `5` counts as `5` | Expected |

---

## Modules

| Problem | Cause | Solution |
|---------|-------|----------|
| `ShopCore API is not available` at startup | ShopCore isn't loaded, or is too old to publish `ShopCore.API.v2` | Install or update ShopCore, and fix its own startup errors first |
| `Skipping item '<id>' because …` | The item breaks the rule the message names | Fix the item |
| `Failed to register <kind> item '<id>'.` | Another module already has that id | Rename one of them |
| Item edits were lost, and the defaults are back | The file had a JSON error — `Failed loading module config.` in the log — or `Items` was empty | Fix the JSON and re-enter the items. Keep a copy before editing |
| Module file edits are ignored | Not reloaded | Run `!reloadmodulesconfig`. Shop_PlayerModels needs `sw plugins reload Shop_PlayerModels` |
| `Module config file name collision detected for '<file>'` | Two modules use one file name | Give one of them another name; for a third-party module, ask its author |
| Shop_CustomWeapon or Shop_VIP isn't in `Modules.zip` | They aren't part of the release | Build them — [Building](Building) |

---

## Ledger

| Problem | Cause | Solution |
|---------|-------|----------|
| The ledger is empty after a restart | It is kept in memory | Turn on `Ledger.Persistence.Enabled` — [Storage](Storage#ledger) |
| `Unsupported ledger persistence provider '<provider>'. Falling back to in-memory ledger.` | `Provider` isn't `sqlite`, `mysql`, `mariadb` or `auto` | Fix `Provider` |
| `Unable to resolve mysql connection string for ledger persistence. Falling back to in-memory ledger.` | `mysql` with no `ConnectionString`, and a `ConnectionName` that isn't MySQL or MariaDB | Set one — [Storage](Storage#connections) |
| `Failed to initialize FreeSql ledger store. Falling back to in-memory ledger.` | The database refused the connection | Check the connection |
| Timed income and starting balances aren't in the ledger | They aren't recorded | Expected |

---

## Commands

| Problem | Cause | Solution |
|---------|-------|----------|
| `Cannot register command '<name>' because it is already registered.` | Another plugin has the name | Rename it — [Commands](Commands#renaming-commands) |
| An admin command is refused | The player lacks `shopcore.admin.credits` | Grant it, or change `Commands.Admin.Permission` |
| `This command is available only in-game.` | A player command run from the server console | Expected |
| A command change didn't apply | Commands are re-registered only on `!shopcorereload` or a restart | Run `!shopcorereload` |
