# Menus

Everything is in one menu: `!shop`. `!buy` and `!inventory` open a part of it.

---

## Tree

```
Shop                                                           !shop
├─ Credits: <n>                    your balance, not selectable
├─ Buy                                                         !buy
│  └─ <category> (<count>)
│     └─ <subcategory> (<count>)   when the category has them
│        └─ <item> [<price>]       duration in the hint
│           ├─ Preview item                                    when the item has a preview
│           └─ Buy [<price>]
└─ Inventory                       items you own               !inventory
   └─ <category> (<count>)
      └─ <subcategory> (<count>)   when the category has them
         └─ <item>                 time left in the hint
            ├─ Status: <state>     Equipped or Unequipped
            ├─ Duration: <time>    counts down
            ├─ Equip item          Unequip item while equipped
            └─ Sell [+<refund>]    or "This item cannot be sold"
```

- A category without subcategories opens its items directly. In one with subcategories, items without one sit under **General**.
- Buying returns you to the item list, selling to the inventory's.
- Times read `1 Hour 0 Minutes 0 Seconds`, or `Permanent`.
- One-time purchases never reach **Inventory** — [Items](Items#types).

Categories, their names and their order: [Items](Items#categories).

---

## Item pages

**Buy** → item:

| Row | Shows |
|-----|-------|
| `<item> [<price>]` | Name and price, with the duration in the hint |
| **Preview item** | Try the item — [Items](Items#previews) |
| **Buy [price]** | Buy it, which also equips it |

**Inventory** → item:

| Row | Shows |
|-----|-------|
| **Status** | `Equipped` or `Unequipped` |
| **Duration** | Time left, or `Permanent` |
| **Equip item**, **Unequip item** | Switch it — [Items](Items#equipping) |
| **Sell [+refund]** | Sell it — [Items](Items#selling). **This item cannot be sold** when it can't |

Rows per page: `Menus.MaxVisibleItems`. Players stand still while a shop menu is open with `Menus.FreezePlayerWhileOpen` — [Configuration](Configuration#menus).

---

## Keys

Defaults: **Shift** up, **F** down, **E** select, **Tab** close.

Change them in SwiftlyS2's `configs/menus/menus.jsonc` (template: `menus.example.jsonc`), not in any ShopCore file:

| Block | Applies to |
|-------|------------|
| `"core.menu"` | Every menu |
| A menu id, such as `"shopcore.main"` | That menu |

ShopCore's menu ids: `shopcore.main`, `shopcore.buy.categories`, `shopcore.buy.subcategories`, `shopcore.buy.items`, `shopcore.buy.item`, `shopcore.inventory.categories`, `shopcore.inventory.subcategories`, `shopcore.inventory.items`, `shopcore.inventory.item`.

Keys work with the `Buttons` input method. With `Chat`, players type `!1`, `!2`, …

The scroll and close sounds are set in the same file, under `MenuSounds`. `Menus.EnableMenuSound` only silences the select sound.

---

## For module and renderer authors

Every item row and item page carries its `ShopItemDefinition` as its `Tag`, and every category and subcategory row the `ShopItemDefinition[]` it opens, so a custom renderer can draw them — [API Reference](API-Reference#menus).
