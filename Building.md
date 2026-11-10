# Building

Building ShopCore and its modules from source.

---

## Requirements

| | |
|---|---|
| **.NET SDK** | 10.0.102 or a later 10.0 feature band — `global.json` |
| **SwiftlyS2** | Restored automatically from NuGet |
| **Git** | For cloning |

No server or database is needed to build.

---

## Clone

```bash
git clone https://github.com/SwiftlyS2-Plugins/ShopCore.git
cd ShopCore
```

---

## Build

Core, with its contract:

```bash
dotnet build ShopCore/ShopCore.csproj -c Release
```

A module:

```bash
dotnet build Modules/Shop_Healthshot/Shop_Healthshot.csproj -c Release
```

Shop_CustomWeapon and Shop_VIP build differently — publish them:

```bash
dotnet publish Modules/Shop_VIP/Shop_VIP.csproj -c Release
```

| Project | Ready-to-copy output |
|---------|----------------------|
| Core | `build/plugins/ShopCore/`, with `resources/exports/ShopCore.Contract.dll` |
| Any other module | `build/plugins/<module>/` |
| Shop_CustomWeapon, Shop_VIP | `Modules/<module>/build/<module>.zip`, holding the `<module>/` folder |

Copy the folders into `addons/swiftlys2/plugins/`.

---

## Layout

```
ShopCore.Contract/        The shared interface modules build against
ShopCore/                 Core
  libs/                   Cookies.Contract.dll, Economy.Contract.dll, for compiling only
  resources/
    translations/         en.jsonc, tr.jsonc, zh-CN.jsonc
  src/
Modules/
  Shop_Bhop/              One project per module, each building on its own
  …
  Shop_VIP/
```

---

## Releases

[`release.yml`](https://github.com/SwiftlyS2-Plugins/ShopCore/blob/main/.github/workflows/release.yml) builds a release from a pushed `v<version>` tag, which must match `Version` in `ShopCore/src/ShopCore.cs`. It publishes `ShopCore v<version>.zip` and `Modules.zip`, which holds only the modules that build into `build/plugins/`.
