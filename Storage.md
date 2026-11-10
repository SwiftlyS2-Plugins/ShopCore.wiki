# Storage

ShopCore keeps no player data of its own: credits live in Economy, owned items in Cookies. Only the [ledger](#ledger) is ShopCore's.

---

## Credits

An Economy wallet named by `Credits.WalletName`, default `credits`, in Economy's database. ShopCore asks Economy to save a player's data when they disconnect. Servers that share the database share balances.

---

## Items

Player cookies in the [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies) plugin, three keys per owned item:

| Key | Holds |
|-----|-------|
| `shopcore:item:owned:<id>` | `true` while the player owns the item |
| `shopcore:item:enabled:<id>` | `true` while it is equipped |
| `shopcore:item:expireat:<id>` | When it expires, in Unix seconds. Absent for a permanent item |

`<id>` is the item id in lowercase. `shopcore:credits:starting-balance-applied` marks a player who has had the [starting balance](Credits#starting-balance).

- Servers that share the Cookies database share owned items. An item shows on a server only if a module there registers its id.
- Removing an item from a module's file leaves the keys. Adding it back with the same id returns it to its owners.
- To take an item from a player, remove its three keys. The Cookies README says how to edit its table from outside.

---

## Ledger

Every purchase, sale and credit change made through ShopCore.

| Action | Recorded for | Amount |
|--------|--------------|--------|
| `purchase` | Buying an item | The price |
| `sell` | Selling an item | The refund |
| `credits_add` | `!givecredits`, a gift received, module payouts such as Shop_Rewards | Credits added |
| `credits_subtract` | `!removecredits`, a gift sent, a Shop_Coinflip bet | Credits taken |

The starting balance, timed income and changes made through Economy itself are not recorded.

By default the ledger is kept in memory: the newest `Ledger.MaxInMemoryEntries`, lost on restart and on `!shopcorereload`. With `Ledger.Persistence.Enabled` on it goes to the `shopcore_ledger` table, with no limit. Nothing in-game shows it — read the table, or use the [API](API-Reference#ledger). `!shopstatus` names where it is kept: `InMemory`, `FreeSql(Sqlite)` or `FreeSql(MySql)`.

### Connections

| `Provider` | Connection used |
|------------|-----------------|
| `sqlite` | `ConnectionString`; else the `ConnectionName` connection, if it is SQLite; else `addons/swiftlys2/data/ShopCore/shopcore_ledger.sqlite3` |
| `mysql`, `mariadb` | `ConnectionString`; else the `ConnectionName` connection, if it is MySQL or MariaDB |
| `auto` | `mysql` or `sqlite`, by the driver of the `ConnectionName` connection; `sqlite` for any other driver |

- A SQLite `ConnectionString` can be a plain file path, relative to `addons/swiftlys2/data/ShopCore/`. `${PluginDataDirectory}` stands for that folder.
- A MySQL `ConnectionString` can be a connection string or a `mysql://user:password@host:3306/database` URL.
- PostgreSQL isn't supported.
- A connection that fails, or `mysql` with no connection to use, falls back to memory with a warning.

```jsonc
{
  "Main": {
    "Ledger": {
      "Persistence": {
        "Enabled": true,
        "Provider": "mysql",
        "ConnectionName": "shop"
      }
    }
  }
}
```

Writes the ledger to the `shop` connection in `configs/database.jsonc`, which must be MySQL or MariaDB. Apply with `!shopcorereload`.

### Table

`shopcore_ledger`, created by `AutoSyncStructure`:

| Column | Holds |
|--------|-------|
| `Id` | Row number |
| `TimestampUnixSeconds` | When, in Unix seconds |
| `SteamId` | The player's SteamID64 |
| `PlayerId` | Their slot at the time |
| `PlayerName` | Their name at the time |
| `Action` | `purchase`, `sell`, `credits_add` or `credits_subtract` |
| `Amount` | Credits moved |
| `BalanceAfter` | The balance afterwards |
| `ItemId` | The item, for `purchase` and `sell` |
| `ItemDisplayName` | Its name at the time |
