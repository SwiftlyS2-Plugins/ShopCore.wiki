# Items

Modules add the items; ShopCore sells them. Each module keeps its items in its own file in `addons/swiftlys2/configs/plugins/ShopCore/modules/` — [Modules](Modules#configuration).

- Edits apply on `!reloadmodulesconfig`.
- The first start writes the module's default items. At a later load, an empty `Items` list is overwritten with them; a file that can't be read is not — [Modules](Modules#configuration).
- An item that fails a check is skipped with a warning naming it: `Skipping item '<id>' because …`.
- Item ids are shared by every module. An id that is already taken is not registered.

---

## Item fields

The fields the item modules share. Each module's page lists which of them it takes, its own fields, and any default that differs.

| Field | Default | Description |
|-------|---------|-------------|
| `Id` | — | Unique across every module, in any case. Changing it takes the item from everyone who owns it |
| `DisplayName` | `""` | Name in the menus |
| `DisplayNameKey` | `""` | Key in the module's translation files. Wins over `DisplayName` |
| `Price` | — | Credits to buy. A whole number above `0` |
| `SellPrice` | `null` | Credits back on sale. `null` = `Price` × `Behavior.DefaultSellRefundRatio` |
| `DurationSeconds` | `0` | How long the item lasts after purchase. `0` = permanent |
| `Type` | `"Temporary"` | `Temporary`, `Permanent`, `Passive` or `Consumable` — [Types](#types) |
| `Team` | `"Any"` | `Any`, `T` or `CT`: who sees and buys it |
| `Enabled` | `true` | `false` takes it out of **Buy**. Owners keep using it |
| `CanBeSold` | `true` | `false` hides **Sell** |
| `RequiredPermission` | `""` | Permission needed to buy. `""` = everyone |

A `DisplayNameKey` missing from the translation files shows as `en.<key>`. To name an item yourself, set `DisplayName` and leave `DisplayNameKey` empty.

---

## Types

Expiry comes from `DurationSeconds` alone, whatever the type.

| Type | Does |
|------|------|
| `Temporary` | Needs `DurationSeconds` above `0` |
| `Permanent` | Leaves the duration out of the item's name |
| `Passive` | Nothing of its own |
| `Consumable` | A one-time purchase: applied at once, never in the inventory, can't be sold. Most modules refuse it |

---

## Durations

- A timed item's clock starts at purchase and runs in real time — offline, unequipped and through map changes.
- When it runs out, the item leaves the inventory. The player sees `Your item <name> has expired.` the next time the item is checked: when its effect would apply, or when they open **Inventory**.
- **Buy** shows the full duration; **Inventory** shows what is left.

---

## Equipping

- Buying an item equips it. **Inventory** → item → **Equip item** or **Unequip item** switches it.
- Most modules keep one of their items equipped: equipping another unequips the first. Shop_Flags and Shop_Healthshot apply every equipped item; Shop_CustomWeapon keeps one per weapon, and one knife.

---

## Selling

**Inventory** → item → **Sell [+N]**. The refund is `SellPrice`, or `Price` × `Behavior.DefaultSellRefundRatio` rounded to a whole number, halves up.

- `Price` 450 with no `SellPrice` refunds 225 at the default ratio.
- The refund is the same however much time a timed item has left.
- With `Behavior.AllowSelling` or the item's `CanBeSold` off, the row reads **This item cannot be sold**.
- A refund of `0` can't be paid: the sale fails with `has an invalid amount for this economy`.

---

## Previews

**Buy** → item → **Preview item**. One preview per `Behavior.PreviewCooldownSeconds` per player.

| Module | Preview |
|--------|---------|
| [Shop_Bhop](Module-Bhop) | 8 s of bhop. Once per 12 s |
| [Shop_CustomWeapon](Module-CustomWeapon) | The model in front of you for 8 s, or the skin on the weapon you carry |
| [Shop_Healthshot](Module-Healthshot) | What the item does, in chat |
| [Shop_HitSounds](Module-HitSounds) | The sound, once |
| [Shop_Killscreen](Module-Killscreen) | The effect, once |
| [Shop_Parachute](Module-Parachute) | 10 s of parachute |
| [Shop_PlayerColor](Module-PlayerColor) | 8 s of the colour |
| [Shop_PlayerModels](Module-PlayerModels) | The model in front of you for 8 s |
| [Shop_SmokeColor](Module-SmokeColor) | Your smokes, for 15 s |
| [Shop_Tracers](Module-Tracers) | 12 s of tracers |
| [Shop_Flags](Module-Flags) | None, though **Preview item** shows |

Shop_DecoyTeleport items have no **Preview item** row, and Shop_VIP items have none unless their `AllowPreview` is on.

---

## Categories

Each module puts its items in `Settings.Category`. `Category/Subcategory`, or `Category > Subcategory`, adds a level; deeper levels join into the subcategory's name.

- **Buy** lists the categories with their item counts. A category with subcategories lists those, with **General** for its items that have none.
- Names come from ShopCore's translation files: `shop.menu.category.<name>` for the first level, `shop.menu.subcategory.<name>` for the second. `<name>` is lowercase with spaces and symbols as `_`: `Hit Sounds` → `shop.menu.subcategory.hit_sounds`. A name with no key is shown as written.
- Categories are sorted by name; items by price, then name.

| Module | Category |
|--------|----------|
| [Shop_Bhop](Module-Bhop) | `Movement/Bhop` |
| [Shop_CustomWeapon](Module-CustomWeapon) | `Weapons/Custom`, then a level per weapon type |
| [Shop_DecoyTeleport](Module-DecoyTeleport) | `Abilities` |
| [Shop_Flags](Module-Flags) | `Permissions/Flags` |
| [Shop_Healthshot](Module-Healthshot) | `Healings` |
| [Shop_HitSounds](Module-HitSounds) | `Sounds/Hit Sounds` |
| [Shop_Killscreen](Module-Killscreen) | `Visuals/Kill Screens` |
| [Shop_Parachute](Module-Parachute) | `Movement/Parachute` |
| [Shop_PlayerColor](Module-PlayerColor) | `Visuals/Player Colors` |
| [Shop_PlayerModels](Module-PlayerModels) | `Visuals/Player Models` |
| [Shop_SmokeColor](Module-SmokeColor) | `Visuals/Smoke Colors` |
| [Shop_Tracers](Module-Tracers) | `Visuals/Tracers` |
| [Shop_VIP](Module-VIP) | `VIP/Memberships` |

---

## Teams

With `Team` `T` or `CT`, only that team sees the item in **Buy** and can buy it; spectators see `Any` items only. An owned item keeps working after a team change, except a [Shop_PlayerModels](Module-PlayerModels) model, which applies only while the player is on its `Team`.

---

## Adding an item

A black smoke for a day: add this to `Items` in Shop_SmokeColor's `smokecolor_config.jsonc`, then run `!reloadmodulesconfig`.

```jsonc
{
  "Id": "black_smoke_daily",
  "DisplayNameKey": "item.temporary.name",
  "Price": 900,
  "SellPrice": null,
  "DurationSeconds": 86400,
  "Type": "Temporary",
  "Team": "Any",
  "Enabled": true,
  "CanBeSold": true,
  "ColorName": "Black",
  "Color": [ 20, 20, 20 ]
}
```

| In the menus | Shows |
|--------------|-------|
| Where | **Visuals** → **Smoke Colors** |
| Row | `Black Smoke (24 Hours) [900]` — `item.temporary.name` is `{0} Smoke ({1})` |
| **Sell** | `+450` — no `SellPrice`, so half the price |
