# Shop_Coinflip

`!coinflip <amount>`: bet credits on a coin toss. **Kind: credits** — adds no items.

---

## Commands

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!coinflip <amount>` | — | None | Bet `<amount>` credits |

Names and permission come from `Commands` and `CommandPermission` below. Console: `sw_coinflip`, or `coinflip` with `RegisterAsRawCommands` on.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/coinflip_config.jsonc`. Edits apply on `!reloadmodulesconfig`.

```jsonc
{
  "Main": {
    "UseCorePrefix": true,
    "Enabled": true,
    "Commands": [],
    "RegisterAsRawCommands": false,
    "CommandPermission": "",
    "MinimumBet": 10,
    "MaximumBet": 5000,
    "BetCooldownSeconds": 15,
    "WinChance": 0.5,
    "WinMultiplier": 2
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Enabled` | `true` | `false` answers every bet with `Coinflip is currently disabled.` |
| `Commands` | `[]` | Command names. `[]` = `["coinflip"]` |
| `RegisterAsRawCommands` | `false` | Console names without `sw_` |
| `CommandPermission` | `""` | Permission to bet. `""` = everyone |
| `MinimumBet` | `10` | Smallest bet. At least `1` |
| `MaximumBet` | `5000` | Largest bet. At least `MinimumBet` |
| `BetCooldownSeconds` | `15` | Seconds between one player's bets. `0` = none |
| `WinChance` | `0.5` | Chance to win. `0.01`–`1` |
| `WinMultiplier` | `2` | A win pays the bet times this. Above `0` |

---

## Betting

The bet is taken first. A win pays the bet × `WinMultiplier`, rounded, at least 1 credit.

A bet of 100 at the defaults: a win pays 200, so the player is 100 up; a loss leaves them 100 down.

Both the bet and the payout are recorded in the [ledger](Storage#ledger).

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| `!cf` does nothing | `Commands` `[]` means `coinflip` alone | Add `"cf"` to `Commands` |
| "Coinflip is currently disabled." | `Enabled` is `false` | Set it `true` |
| "Invalid bet. Allowed range: <min>-<max>." | The amount isn't a whole number | Bet a whole number |
| "Please wait <n>s before betting again." | `BetCooldownSeconds` | Expected |
| "Cannot register coinflip command '<name>' because it is already registered." | Another plugin has the name | Rename it in `Commands` |
