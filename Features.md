# Features

| Feature | What you get |
|---------|--------------|
| Shop menu | **Buy** and **Inventory**, by category and subcategory, in `!shop` — [Menus](Menus) |
| Credits | An Economy wallet, shown with `!credits` and at the top of the shop — [Credits](Credits) |
| Starting balance | New players raised to a set balance — [Credits](Credits#starting-balance) |
| Timed income | Credits for every player on a timer — [Credits](Credits#timed-income) |
| Gifting | Players give each other credits, `!giftcredits` — [Credits](Credits#gifting) |
| Admin commands | Give or take credits, reload, status — [Commands](Commands#admin-commands) |
| Owned items | Bought items stay in **Inventory**, to equip, unequip and sell — [Items](Items#equipping) |
| Timed items | Items that run out a set time after purchase — [Items](Items#durations) |
| Selling | A fixed refund per item, or a share of its price — [Items](Items#selling) |
| Previews | Try an item before buying it — [Items](Items#previews) |
| Team and permission limits | Items for T or CT only, or for players with a permission — [Items](Items#item-fields) |
| Transaction ledger | Purchases, sales and credit changes, in memory or in SQLite or MySQL — [Storage](Storage#ledger) |
| Multi-server | Servers sharing Economy and Cookies share credits and items — [Storage](Storage) |
| Live reload | `!shopcorereload` and `!reloadmodulesconfig` apply edits without a restart — [Configuration](Configuration) |
| Translations | English, Turkish and Simplified Chinese |
| Module API | Other plugins add items, move credits and react to purchases — [API Reference](API-Reference) |

---

## Modules

| Module | Adds |
|--------|------|
| [Shop_Bhop](Module-Bhop) | Auto-bunnyhop |
| [Shop_Coinflip](Module-Coinflip) | `!coinflip`, a credit bet |
| [Shop_CustomWeapon](Module-CustomWeapon) | Custom weapon looks and knives |
| [Shop_DecoyTeleport](Module-DecoyTeleport) | A teleporting decoy |
| [Shop_Flags](Module-Flags) | Permissions while equipped |
| [Shop_Healthshot](Module-Healthshot) | Healthshots |
| [Shop_HitSounds](Module-HitSounds) | Hit sounds |
| [Shop_Killscreen](Module-Killscreen) | A kill effect |
| [Shop_Parachute](Module-Parachute) | A parachute |
| [Shop_PlayerColor](Module-PlayerColor) | Player colours |
| [Shop_PlayerModels](Module-PlayerModels) | Player models |
| [Shop_Rewards](Module-Rewards) | Credits for kills and wins |
| [Shop_SmokeColor](Module-SmokeColor) | Smoke colours |
| [Shop_Tracers](Module-Tracers) | Bullet tracers |
| [Shop_VIP](Module-VIP) | VIPCore groups |

---

## Not included

| | Instead |
|---|---|
| Items of its own | [Modules](Modules) add them |
| A credits database | Economy keeps the credits — [Storage](Storage#credits) |
| An item database | Owned items are Cookies keys — [Storage](Storage#items) |
| Credits for offline players | `!givecredits` reaches players on the server only |
| A ledger viewer | Read the `shopcore_ledger` table, or use the [API](API-Reference#ledger) |
