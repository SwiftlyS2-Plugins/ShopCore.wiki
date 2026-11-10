# Installation

## Requirements

- SwiftlyS2
- [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies) — keeps who owns which item
- [Economy](https://github.com/SwiftlyS2-Plugins/Economy) — keeps the credits
- For [Shop_VIP](Module-VIP) only: [VIPCore](https://github.com/SwiftlyS2-Plugins/VIPCore)

---

## Steps

1. Install Cookies and Economy, if the server doesn't have them yet.
2. Unzip `ShopCore v<version>.zip` from the [latest release](https://github.com/SwiftlyS2-Plugins/ShopCore/releases/latest) into `addons/swiftlys2/plugins/`.
3. From the release's `Modules.zip`, copy the folders of the modules you want out of `Modules/` into `addons/swiftlys2/plugins/` — [Modules](Modules).
4. Restart the server.

Without Cookies or Economy, ShopCore loads but registers no commands and logs `ShopCore dependencies are missing or incompatible`.

---

## Where things are

| What | Path |
|------|------|
| Plugin | `addons/swiftlys2/plugins/ShopCore/` |
| Config | `addons/swiftlys2/configs/plugins/ShopCore/shopcore.jsonc`, created on first start — [Configuration](Configuration) |
| Module configs | `addons/swiftlys2/configs/plugins/ShopCore/modules/` — [Modules](Modules#configuration) |
| Translations | `addons/swiftlys2/plugins/ShopCore/resources/translations/` — `en.jsonc`, `tr.jsonc`, `zh-CN.jsonc` |
| API contract | `addons/swiftlys2/plugins/ShopCore/resources/exports/ShopCore.Contract.dll` — [API Integration](API-Integration) |
| Ledger database | `addons/swiftlys2/data/ShopCore/shopcore_ledger.sqlite3`, once SQLite persistence is on — [Storage](Storage#ledger) |

---

## Verify

| Check | Expect |
|-------|--------|
| `!shop` | Your credits, **Buy** and **Inventory** |
| `!shopstatus` | `Dependencies -> Cookies: True, Economy: True` |
| **Buy** | A category for each item module installed |
| Console, for most modules | `Shop_<Name> initialized. RegisteredItems=<n>` |

---

## Modules

Copy each module's folder next to ShopCore and restart. Order doesn't matter. See [Modules](Modules).
