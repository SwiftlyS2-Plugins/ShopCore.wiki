# Modules

Modules are separate plugins that add items, or other ways to earn and spend credits. Copy a module's folder from the release's `Modules.zip` into `addons/swiftlys2/plugins/`, next to ShopCore, and restart; order doesn't matter. A module that can't reach ShopCore adds nothing; most log `ShopCore API is not available`.

---

## Official modules

| Module | Kind | Adds |
|--------|------|------|
| [Shop_Bhop](Module-Bhop) | equipable | Auto-bunnyhop, with an optional speed cap |
| [Shop_Coinflip](Module-Coinflip) | credits | `!coinflip` — bet credits on a coin toss |
| [Shop_CustomWeapon](Module-CustomWeapon) | equipable | Custom weapon models and skins, and custom knives |
| [Shop_DecoyTeleport](Module-DecoyTeleport) | one-time | A decoy that teleports you to where it lands |
| [Shop_Flags](Module-Flags) | equipable | A permission while the item is equipped |
| [Shop_Healthshot](Module-Healthshot) | one-time, equipable | A healthshot now, or one every round |
| [Shop_HitSounds](Module-HitSounds) | equipable | A sound each time you hit a player |
| [Shop_Killscreen](Module-Killscreen) | equipable | A screen effect on every kill |
| [Shop_Parachute](Module-Parachute) | equipable | Hold **E** to glide down |
| [Shop_PlayerColor](Module-PlayerColor) | equipable | A coloured or rainbow player model |
| [Shop_PlayerModels](Module-PlayerModels) | equipable | A different player model |
| [Shop_Rewards](Module-Rewards) | credits | Credits for kills, assists, MVPs and wins |
| [Shop_SmokeColor](Module-SmokeColor) | equipable | Coloured smoke from your smoke grenades |
| [Shop_Tracers](Module-Tracers) | equipable | A beam to every bullet impact |
| [Shop_VIP](Module-VIP) | one-time | VIPCore groups |

---

## Kinds

| Kind | Does |
|------|------|
| `equipable` | Sells items that stay in **Inventory**, to equip, unequip and sell |
| `one-time` | Sells purchases that apply at once and never reach **Inventory** |
| `credits` | Adds no items: pays out or takes credits |

| Combination | OK |
|-------------|----|
| Any modules together | Yes — each keeps to its own items |
| Two modules with an item of the same `Id` | **No** — the second item is not registered, with a warning |
| Shop_Bhop on a server where everyone has bhop | **No** — Shop_Bhop turns `sv_enablebunnyhopping` and `sv_autobunnyhopping` off whenever nobody has bhop equipped |
| Shop_PlayerModels with another plugin that sets player models or agents | Yes — an equipped model replaces the other plugin's agent at spawn. Unequipping, selling or expiry of a model for the player's current team puts the team's default model on until the next spawn |
| Shop_PlayerColor with another plugin that colours players | **No** — every spawn without a colour equipped resets the player to white |

---

## Configuration

Each module's file is in `addons/swiftlys2/configs/plugins/ShopCore/modules/`, created on first start, with its settings under `Main`:

| Module | File | Commands |
|--------|------|----------|
| Shop_Bhop | `bhop_config.jsonc` | — |
| Shop_Coinflip | `coinflip_config.jsonc` | `!coinflip`, `!cf` |
| Shop_CustomWeapon | `customweapon_items.jsonc` | `!cw_debug` |
| Shop_DecoyTeleport | `decoy_teleport_config.jsonc` | — |
| Shop_Flags | `flags_config.jsonc` | — |
| Shop_Healthshot | `healthshot_config.jsonc` | — |
| Shop_HitSounds | `hitsounds_config.jsonc` | — |
| Shop_Killscreen | `killscreen_config.jsonc` | — |
| Shop_Parachute | `parachute_config.jsonc` | — |
| Shop_PlayerColor | `playercolor_config.jsonc` | — |
| Shop_PlayerModels | `playermodels_config.jsonc` | — |
| Shop_Rewards | `rewards_config.jsonc` | — |
| Shop_SmokeColor | `smokecolor_config.jsonc` | — |
| Shop_Tracers | `tracers_config.jsonc` | — |
| Shop_VIP | `vip_items.jsonc` | — |

`!reloadmodulesconfig` reloads every module that reads its file through ShopCore, which the official ones all do. A file that can't be read — invalid JSON, or a value of the wrong type — is never overwritten: its module runs on its defaults, and logs `Module config '<path>' could not be read.`, until the file is fixed and reloaded. The fields every item module shares: [Items](Items#item-fields).

Writing your own module: [API Integration](API-Integration).
