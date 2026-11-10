# API Integration

How to build a module: a plugin that adds items to ShopCore. The [official modules](https://github.com/SwiftlyS2-Plugins/ShopCore/tree/main/Modules) are the reference implementations; Shop_Killscreen is the shortest.

Shared-interface key: `ShopCore.API.v2`.

---

## 1. Reference the contract

`ShopCore.Contract.dll` ships in the release zip under `ShopCore/resources/exports/`.

```xml
<Reference Include="ShopCore.Contract">
  <HintPath>path\to\ShopCore.Contract.dll</HintPath>
  <Private>false</Private>
</Reference>
```

`Private` `false` is required. A copy of the contract next to your plugin is a second type identity for the same interface, and acquiring the API fails with no build error.

---

## 2. Acquire the API

```csharp
private IShopCoreApiV2? shopApi;

public override void UseSharedInterface(IInterfaceManager interfaceManager)
{
    shopApi = null;
    if (!interfaceManager.HasSharedInterface("ShopCore.API.v2"))
        return;

    try
    {
        shopApi = interfaceManager.GetSharedInterface<IShopCoreApiV2>("ShopCore.API.v2");
    }
    catch (Exception ex)
    {
        Core.Logger.LogError(ex, "Failed to resolve ShopCore.API.v2.");
    }
}

public override void OnSharedInterfaceInjected(IInterfaceManager interfaceManager)
{
    if (shopApi is null)
    {
        Core.Logger.LogWarning("ShopCore API is not available. MyModule items will not be registered.");
        return;
    }

    RegisterItemsAndHandlers();
}
```

Not in `Load` — the shared interface doesn't exist there yet. SwiftlyS2 runs both overrides again whenever a plugin loads or unloads, so `RegisterItemsAndHandlers` starts by undoing the previous registration — [step 6](#6-clean-up).

---

## 3. Load your config

```csharp
var config = shopApi.LoadModuleConfig<MyModuleConfig>("MyModule", "mymodule_config.jsonc", "Main");
if (config.Items.Count == 0)
{
    config = CreateDefaultConfig();
    shopApi.SaveModuleConfig("MyModule", config, "mymodule_config.jsonc", "Main");
}
```

The file goes in ShopCore's `modules/` folder, beside every other module's items.

- Pass your plugin's `Id` first: `!reloadmodulesconfig` reloads the plugins that loaded a config this way.
- Name the file after your module. Only the file name is kept, and every module shares the folder.
- A missing file is written from `new MyModuleConfig()`, with its list empty, before it is read — so write your defaults when the list comes back empty.
- A file the operator broke also comes back as `new MyModuleConfig()`. `SaveModuleConfig` then refuses to replace it, so your defaults run from memory until the file is fixed.
- Start every list in your config class empty. Values from the file are added to whatever the class puts there, so a default in the initializer could never be removed.
- Load it in `RegisterItemsAndHandlers`, not once in `Load`, so a reload picks up edits.

---

## 4. Register your items

```csharp
var item = new ShopItemDefinition(
    Id: "mymodule_glow_hourly",
    DisplayName: "Glow (1 Hour)",
    Category: "Visuals/Glow",
    Price: 900,
    SellPrice: null,
    Duration: TimeSpan.FromHours(1),
    Type: ShopItemType.Temporary,
    Team: ShopItemTeam.Any,
    DisplayNameResolver: player => player is null
        ? Core.Localizer["item.glow.name"]
        : Core.Translation.GetPlayerLocalizer(player)["item.glow.name"]);

if (shopApi.RegisterItem(item))
    registeredItemIds.Add(item.Id);
else
    Core.Logger.LogWarning("Failed to register item '{ItemId}'.", item.Id);
```

- Keep the ids you registered in a set that ignores case: ShopCore lowercases them, and [step 6](#6-clean-up) unregisters them.
- `IsEquipable`, `true` by default, with any type but `Consumable` makes an item the player owns, equips and can sell. Anything else is a one-time purchase.
- `Price` must be a whole number above `0`, or nobody can buy the item.
- `DisplayNameResolver` names the item in each player's language; `DisplayName` is the fallback.

---

## 5. Apply the effect

```csharp
shopApi.OnItemToggled += OnItemToggled;   // equipped or unequipped, purchases included
shopApi.OnItemExpired += OnItemExpired;
shopApi.OnItemSold += OnItemSold;
shopApi.OnItemPreview += OnItemPreview;

private void OnItemToggled(IPlayer player, ShopItemDefinition item, bool enabled)
{
    if (!registeredItemIds.Contains(item.Id))
        return;

    // start or stop the effect
}

[GameEventHandler(HookMode.Post)]
public HookResult OnPlayerSpawn(EventPlayerSpawn e)
{
    var player = Core.PlayerManager.GetPlayer(e.UserId);
    if (player is null || shopApi is null)
        return HookResult.Continue;

    foreach (var itemId in registeredItemIds)
    {
        if (shopApi.IsItemEnabled(player, itemId))
        {
            // apply the effect
        }
    }

    return HookResult.Continue;
}
```

| Event | Use it to |
|-------|-----------|
| `OnItemToggled` | Start or stop an equipable item's effect. Fires on purchase too |
| `OnItemPurchased` | Apply a one-time purchase |
| `OnItemExpired`, `OnItemSold` | Clean up. `OnItemToggled(false)` has already fired if the item was equipped |
| `OnItemPreview` | Preview your item |
| `OnBeforeItemPurchase` | Refuse a purchase with `context.Block(...)` |

- Every handler hears about every module's items: return early for ids that aren't yours.
- `IsItemEnabled` is where expiry happens. Call it where the effect applies, and a lapsed item raises `OnItemExpired` there.
- The official modules unequip their other items in `OnItemToggled(true)`, so one is equipped at a time.
- Don't throw from `OnItemToggled`, `OnItemPurchased`, `OnItemSold` or `OnItemExpired`: the exception escapes into the purchase or sale — [API Reference](API-Reference).

---

## 6. Clean up

```csharp
private void UnregisterItemsAndHandlers()
{
    if (shopApi is null)
        return;

    shopApi.OnItemToggled -= OnItemToggled;
    shopApi.OnItemExpired -= OnItemExpired;
    shopApi.OnItemSold -= OnItemSold;
    shopApi.OnItemPreview -= OnItemPreview;

    foreach (var itemId in registeredItemIds)
        shopApi.UnregisterItem(itemId);

    registeredItemIds.Clear();
}

public override void Unload() => UnregisterItemsAndHandlers();
```

Call it at the start of `RegisterItemsAndHandlers` too. The handshake re-runs on every plugin load and unload, and an unguarded `+=` is one more subscription each time.

---

## 7. Credits

```csharp
if (shopApi.SubtractCredits(player, 50))
{
    // the player paid
}
```

- Amounts are whole numbers above `0`; anything else returns false.
- Every add or subtract is a [ledger](Storage#ledger) entry.
- They send no chat. `GetShopPrefix(player)` gives ShopCore's prefix for your own message.

---

## Checklist

- [ ] `ShopCore.Contract` referenced with `Private` `false`
- [ ] API acquired in `UseSharedInterface`; items registered in `OnSharedInterfaceInjected`
- [ ] Config loaded with `LoadModuleConfig`, your plugin's `Id` and a file name of your own
- [ ] Defaults written when the item list comes back empty
- [ ] Ids prefixed, and compared without case
- [ ] Prices are whole numbers above `0`
- [ ] Every handler returns early for other modules' items
- [ ] Effects call `IsItemEnabled` where they apply
- [ ] No exceptions out of `OnItemToggled`, `OnItemPurchased`, `OnItemSold` or `OnItemExpired`
- [ ] Previous registration undone before registering, and in `Unload`
