# API Reference

Every member of `IShopCoreApiV2`. Key: `ShopCore.API.v2`. See [API Integration](API-Integration) for how to attach.

Events are raised synchronously, inside the call that caused them. `OnBefore…` and `OnItemPreview` handlers are guarded: one that throws is logged and skipped. The other events are not — an exception escapes into the purchase, sale or check that raised it, and later handlers don't run.

Build against the contract shipped with the ShopCore you run: a member it lacks is a `MissingMethodException` at call time, not a build error.

---

## Items

| Member | Description |
|--------|-------------|
| `bool RegisterItem(ShopItemDefinition item)` | Adds an item. False when it is invalid or its id is taken |
| `bool UnregisterItem(string itemId)` | Removes an item. Owners keep their cookies |
| `bool TryGetItem(string itemId, out ShopItemDefinition item)` | An item by id, in any case |
| `IReadOnlyCollection<ShopItemDefinition> GetItems()` | Every registered item |
| `IReadOnlyCollection<ShopItemDefinition> GetItemsByCategory(string category)` | Items whose `Category` is exactly this string, in any case |
| `string GetItemDisplayName(IPlayer? player, ShopItemDefinition item)` | `DisplayNameResolver(player)`, or `DisplayName` when it returns nothing |
| `bool IsItemVisibleToPlayer(IPlayer player, ShopItemDefinition item)` | `Enabled`, and the player's team matches `Team` |
| `event Action<ShopItemDefinition>? OnItemRegistered` | After an item is registered |

```csharp
public sealed record ShopItemDefinition(
    string Id,
    string DisplayName,
    string Category,            // "Visuals/Smoke Colors": "/" or ">" starts a subcategory
    decimal Price,
    decimal? SellPrice,         // null = Price × Behavior.DefaultSellRefundRatio
    TimeSpan? Duration,         // null = permanent
    ShopItemType Type,
    ShopItemTeam Team,
    bool Enabled = true,
    bool CanBeSold = true,
    bool AllowPreview = true,
    bool IsEquipable = true,    // false = a one-time purchase
    Func<IPlayer?, string>? DisplayNameResolver = null)
{
    public string? ImageKey { get; init; }   // a path under panorama/images/econ/, no extension; read by renderers only
}

public enum ShopItemType { Passive = 0, Consumable = 1, Temporary = 2, Permanent = 3 }
public enum ShopItemTeam { Any = 0, T = 2, CT = 3 }
```

| Rule | Why |
|------|-----|
| `RegisterItem` stores `Id` trimmed and in lowercase, and every event hands you that copy | Compare ids case-insensitively, or your own item never matches |
| It refuses an empty `Id` or `Category`, a negative `Price` or `SellPrice`, a `Duration` of zero or less, and a taken id | It returns false and nothing is registered |
| Ids are shared by every module | Prefix yours, such as `mymodule_` |
| Prices and refunds must be whole numbers above `0` | Anything else registers, but the purchase or sale fails with `InvalidAmount` |
| Only an `IsEquipable` item that isn't `Consumable` is owned | Anything else is charged, raises `OnItemPurchased`, and is forgotten: no inventory, no sale, no expiry |
| A spectator's team is neither `T` nor `CT` | They see and buy `Any` items only |

---

## Purchases

| Member | Description |
|--------|-------------|
| `ShopTransactionResult PurchaseItem(IPlayer player, string itemId)` | Buys an item, with ShopCore's chat messages |
| `ShopTransactionResult SellItem(IPlayer player, string itemId)` | Sells an owned item, with ShopCore's chat messages |
| `decimal GetSellPrice(ShopItemDefinition item)` | `SellPrice`, or `Price` × `DefaultSellRefundRatio` rounded half away from zero |
| `bool PreviewItem(IPlayer player, string itemId)` | Runs the preview handlers. True when one ran |
| `event Action<ShopBeforePurchaseContext>? OnBeforeItemPurchase` | Before a purchase. Can block it |
| `event Action<ShopBeforeSellContext>? OnBeforeItemSell` | Before a sale. Can block it |
| `event Action<IPlayer, ShopItemDefinition>? OnItemPurchased` | After the credits are taken |
| `event Action<IPlayer, ShopItemDefinition, decimal>? OnItemSold` | After the refund is paid. The third argument is the refund |
| `event Action<IPlayer, ShopItemDefinition>? OnItemPreview` | **Preview item** was chosen |

```csharp
public sealed record ShopTransactionResult(
    ShopTransactionStatus Status,
    string Message,
    ShopItemDefinition? Item = null,
    decimal CreditsAfter = 0m,
    decimal CreditsDelta = 0m,          // negative on a purchase, positive on a sale
    long? ExpiresAtUnixSeconds = null);

public enum ShopTransactionStatus
{
    Success, ItemNotFound, ItemDisabled, TeamNotAllowed, AlreadyOwned, NotOwned,
    NotSellable, InsufficientCredits, InvalidAmount, InternalError, BlockedByModule
}
```

| Rule | Why |
|------|-----|
| `OnBeforeItemPurchase` runs after the enabled and team checks, before ownership and credits | A block there costs the player nothing |
| Buying an owned item equips it, raising `OnItemToggled(true)` before `OnItemPurchased` | Start an equipable item's effect in `OnItemToggled`; use `OnItemPurchased` for one-time purchases |
| Every handler hears about every module's items | Return early for ids that aren't yours |
| `PreviewItem` returns true, and starts the cooldown, when any handler ran without throwing | It can't tell whether one actually showed a preview |
| `InternalError` means Cookies or Economy is missing | Nothing was charged |

### Blocking

```csharp
public abstract class ShopBeforeActionContext
{
    public IPlayer Player { get; }
    public ShopItemDefinition Item { get; }
    public bool IsBlocked { get; }
    public string Message { get; }
    public string TranslationKey { get; }
    public object[] TranslationArgs { get; }

    public void Block(string message);                                   // sent as written
    public void BlockLocalized(string translationKey, params object[] args);
}

// ShopBeforePurchaseContext, ShopBeforeSellContext,
// ShopBeforeToggleContext — adds bool TargetEnabled
```

| Rule | Why |
|------|-----|
| The first handler to block wins; later ones don't run | Block only your own items |
| `BlockLocalized` reads the key from your translations when the handler's target is your plugin object, else from ShopCore's | Subscribe a method of your plugin class. A key ShopCore lacks shows as `en.<key>` |
| A blocked message gets ShopCore's prefix, unless it already starts with it | Start yours with `GetShopPrefix(player)`, or leave the prefix out |
| A blocked purchase or sale returns `BlockedByModule` | |

---

## Ownership

| Member | Description |
|--------|-------------|
| `bool IsItemOwned(IPlayer player, string itemId)` | Owned and not expired |
| `bool IsItemEnabled(IPlayer player, string itemId)` | Owned, not expired and equipped |
| `bool SetItemEnabled(IPlayer player, string itemId, bool enabled)` | Equips or unequips, with a chat message. False when blocked, not owned or not equipable |
| `long? GetItemExpireAt(IPlayer player, string itemId)` | Expiry in Unix seconds, or null |
| `ShopItemState GetItemState(IPlayer player, string itemId)` | Owned, equipped and expiry, read without side effects |
| `event Action<ShopBeforeToggleContext>? OnBeforeItemToggle` | Before equipping or unequipping. Can block it |
| `event Action<IPlayer, ShopItemDefinition, bool>? OnItemToggled` | After equipping (`true`) or unequipping (`false`) |
| `event Action<IPlayer, ShopItemDefinition>? OnItemExpired` | An owned item ran out |

```csharp
public sealed record ShopItemState(bool Owned, bool Enabled, long? ExpiresAtUnixSeconds)
{
    public static ShopItemState None { get; }   // not owned, not equipped, no expiry
}
```

| Rule | Why |
|------|-----|
| `IsItemOwned`, `IsItemEnabled` and `SetItemEnabled` expire a lapsed item: `OnItemToggled(false)` if it was equipped, then `OnItemExpired`, and a chat message | Call them where the effect applies — that is where expiry is noticed |
| `GetItemState` never expires an item, writes cookies, raises events or sends chat | Use it from a renderer, which draws every frame. A lapsed item reads as not owned |
| `GetItemState` reads the player's controller | Call it on the game thread |
| `GetItemState` answers `None` for a bot, a player without a SteamID, an unknown or non-equipable item, or with Cookies missing | |
| `SetItemEnabled` to the state the item is already in returns true and does nothing | No duplicate events |

---

## Credits

| Member | Description |
|--------|-------------|
| `string WalletKind { get; }` | The Economy wallet — `Credits.WalletName` |
| `decimal GetCredits(IPlayer player)` | Balance. `0` without Economy |
| `bool AddCredits(IPlayer player, decimal amount)` | Adds credits. Records `credits_add` |
| `bool SubtractCredits(IPlayer player, decimal amount)` | Takes credits. False when the balance is short. Records `credits_subtract` |
| `bool HasCredits(IPlayer player, decimal amount)` | Balance at least `amount` |

Amounts must be whole numbers above `0` and no larger than `int.MaxValue`; anything else returns false. None of these sends chat.

---

## Module configs

| Member | Description |
|--------|-------------|
| `T LoadModuleConfig<T>(string modulePluginId, string fileName = "items_config.jsonc", string sectionName = "Main")` | Reads `configs/plugins/ShopCore/modules/<fileName>`, writing it from `new T()` first if it is missing |
| `bool SaveModuleConfig<T>(string modulePluginId, T config, string fileName = "items_config.jsonc", string sectionName = "Main", bool overwrite = true)` | Writes the file as indented JSON. False, writing nothing, over a file the last load couldn't read |

| Rule | Why |
|------|-----|
| Only the file name is kept: folders are dropped, and a rooted path or `..` is refused | Every module shares one folder — name the file after your module |
| Two modules with one file name share the file, with a warning | They overwrite each other's settings |
| A missing or unreadable file gives `new T()`, an empty list included | Check for that, and write your defaults with `SaveModuleConfig` |
| A list your class fills in its initializer is added to, not replaced | Start lists empty, and fill an empty one with your defaults after loading |
| `LoadModuleConfig` records `modulePluginId` | `!reloadmodulesconfig` reloads only plugins that called it — pass your plugin's `Id` |
| A `sectionName` of `""` reads and writes the root object | |

---

## Ledger

| Member | Description |
|--------|-------------|
| `IReadOnlyCollection<ShopLedgerEntry> GetRecentLedgerEntries(int maxEntries = 100)` | Newest first |
| `IReadOnlyCollection<ShopLedgerEntry> GetRecentLedgerEntriesForPlayer(IPlayer player, int maxEntries = 50)` | One player's, newest first |
| `event Action<ShopLedgerEntry>? OnLedgerEntryRecorded` | After every entry |

```csharp
public sealed record ShopLedgerEntry(
    long TimestampUnixSeconds, ulong SteamId, int PlayerId, string PlayerName,
    string Action,                  // purchase, sell, credits_add, credits_subtract
    decimal Amount, decimal BalanceAfter,
    string? ItemId = null, string? ItemDisplayName = null);
```

With [persistence](Storage#ledger) on, both reads query the database and wait for it. Don't call them from an event handler.

---

## Display

| Member | Description |
|--------|-------------|
| `string? GetShopPrefix(IPlayer? player)` | ShopCore's chat prefix, in the player's language, or the server's for `null` |

---

## Menus

Every item row in **Buy** and **Inventory**, and every item page, carries the item's `ShopItemDefinition` as its `Tag`, so a custom renderer can draw it. A category or subcategory row carries the items it opens as a `ShopItemDefinition[]`: in **Buy** those the player can see, in **Inventory** those they own. Requires ShopCore 1.2.0+. ShopCore's menu ids start with `shopcore.` — [Menus](Menus#keys).
