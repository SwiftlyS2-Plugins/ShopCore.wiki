# Shop_CustomWeapon

Custom weapon skins and models, and custom knives. **Kind: equipable** — or one-time, per item, with `IsEquipable` off.

---

## Setup

- The default items point at custom models and subclasses a stock server doesn't have. Replace them with your own.
- Models must reach players' games, such as in a Workshop addon. They are precached when a map loads, so a new one shows after the next map change.
- `resources/templates/template.jsonc`, in the module's folder, holds a long list of ready-made items to copy from.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!cw_debug` | — | `shopcore.admin.debug` | Log the module's items and every live player's weapons to the server console |

Console: `cw_debug`.

---

## Weapons

- Equipping gives you the base weapon, or rebuilds the one you carry, with the item's look. `SelectWeaponOnEquip` switches to it.
- Buying equips the item. With `GrantOnPurchase` off, it waits for your next spawn instead of applying at once.
- At spawn, on joining a team and on joining the server, each equipped item is reapplied to the weapons you carry; at round start, only items with `GrantOnRoundStart`. Buying the base weapon from the buy menu applies it too.
- A knife item replaces your knife. Unequipping, selling or expiry restores the default knife — `weapon_knife_t` for T, `weapon_knife` for CT — and a weapon its plain look.
- One item per base weapon can be equipped, and one knife.
- **Preview item**: an item with a model shows it in front of you for 8 s. One without puts the look on the matching weapon you carry for 8 s, or says `Equip a <name> first to preview this skin.`

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/customweapon_items.jsonc`

```jsonc
{
  "Main": {
    "Settings": {
      "UseCorePrefix": true,
      "Category": "Weapons/Custom"
    },
    "Items": [
      {
        "Id": "custom.ak47.gold",
        "DisplayName": "Golden AK-47",
        "Category": "Rifles",
        "Weapon": "weapon_ak47:ak47_gold_hy",
        "BaseWeapon": "weapon_ak47",
        "VdataName": "ak47_gold_hy",
        "PrecacheModel": "weapons/nozb1/gold_ak47/weapon_gold_ak47_ag2.vmdl",
        "Price": 3500,
        "SellPrice": 1750,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "AllowPreview": true,
        "IsEquipable": true,
        "GrantOnPurchase": true,
        "GrantOnRoundStart": true,
        "SelectWeaponOnEquip": true
      },
      {
        "Id": "custom.butterfly.hiro",
        "DisplayName": "Butterfly Hiro",
        "Category": "Knifes",
        "Weapon": "",
        "BaseWeapon": "weapon_knife_butterfly",
        "VdataName": "scripts/weapons/weapon_knife_butterfly.vdata",
        "PrecacheModel": "weapons/models/butterflu_knife_hiro/butterfly_knife_hiro_ag2.vmdl",
        "Price": 2200,
        "SellPrice": 1100,
        "DurationSeconds": 3600,
        "Type": "Temporary",
        "Team": "Any",
        "Enabled": true,
        "CanBeSold": true,
        "AllowPreview": true,
        "IsEquipable": true,
        "GrantOnPurchase": true,
        "GrantOnRoundStart": true,
        "SelectWeaponOnEquip": false
      }
    ]
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Settings.UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Settings.Category` | `"Weapons/Custom"` | Shop category; each item adds a level — [Categories](#categories) |

### Items

An item needs `BaseWeapon` and a look: `VdataName`, `PrecacheModel`, or both, given directly or through `Weapon`. Of two items with one `Id`, the last wins.

| Field | Default | Description |
|-------|---------|-------------|
| `Id` | — | Unique across every module |
| `DisplayName` | `null` | Name in the menus. `null` = `Id` |
| `Category` | `null` | Level under `Settings.Category`. `null` = by weapon type |
| `Weapon` | `""` | Shorthand for `BaseWeapon` and a look — [Weapon shorthand](#weapon-shorthand) |
| `BaseWeapon` | `null` | Weapon class, such as `weapon_ak47` or `weapon_knife_butterfly` |
| `VdataName` | `null` | Subclass name or `.vdata` path for the look |
| `PrecacheModel` | `null` | `.vmdl` model for the look — not `.vmdl_c` |
| `Price` | — | Credits to buy. A whole number above `0` |
| `SellPrice` | `null` | Credits back on sale. `null` = the default refund ratio |
| `DurationSeconds` | `0` | How long the item lasts. `0` = permanent |
| `Type` | `"Temporary"` | Any type; an unknown one counts as `Temporary` |
| `Team` | `"Any"` | `Any`, `T` or `CT` |
| `Enabled` | `true` | `false` takes it out of **Buy** |
| `CanBeSold` | `true` | `false` hides **Sell** |
| `AllowPreview` | `true` | Show **Preview item** |
| `IsEquipable` | `true` | `false` = a one-time purchase, applied at once |
| `GrantOnPurchase` | `true` | Apply at purchase. `false` = from the next spawn. A one-time item always applies at purchase |
| `GrantOnRoundStart` | `true` | Reapply at round start |
| `SelectWeaponOnEquip` | `true` | Switch to the weapon when equipping gives it |

### Weapon shorthand

`Weapon` is `<class>:<look>` or `<class>|<look>`. A look ending in `.vmdl` is a model; anything else is a subclass.

```jsonc
{
  "Weapon": "weapon_awp|weapons/models/custom/awp_dragon.vmdl"
}
```

`BaseWeapon`, `VdataName` and `PrecacheModel` win over what `Weapon` says.

### Categories

An item's `Category` is added under `Settings.Category`: `Rifles` gives `Weapons/Custom/Rifles`. Without one, the level comes from the weapon:

| Weapons | Level |
|---------|-------|
| Knives | `Knifes` |
| Pistols, rifles, snipers, SMGs, machine guns, shotguns | `Pistols`, `Rifles`, `Snipers`, `SMGs`, `Machine Guns`, `Shotguns` |
| Grenades | `Grenades` |
| Zeus | `Gear` |
| Anything else | The class without `weapon_`: `weapon_foo_bar` → `Foo Bar` |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "[Shop_CustomWeapon] Item '<id>' is missing BaseWeapon and/or appearance data." | No `BaseWeapon`, or no look | Set `BaseWeapon`, and `VdataName` or `PrecacheModel` |
| "[Shop_CustomWeapon] Item '<id>' has invalid weapon specification '<weapon>'." | `Weapon` lacks its `:` or `\|` part | Use `<class>:<look>` |
| A model is missing or shows as an error | Not precached until the next map, or players lack its files | Change map, and get the model to players |
| An item can't be bought: "has an invalid amount for this economy" | `Price` is `0` or negative | Give it a price |
| `!cw_debug` shows nothing in chat | It writes to the server console | Expected |
| A player can't run `!cw_debug` | They lack `shopcore.admin.debug` | Grant it, or run `cw_debug` from the server console |
