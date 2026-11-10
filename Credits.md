# Credits

Credits are an [Economy](https://github.com/SwiftlyS2-Plugins/Economy) wallet, `credits` unless `Credits.WalletName` names another. Players see theirs with `!credits` and at the top of `!shop`.

- Amounts are whole numbers.
- ShopCore never takes a balance below `0`: a purchase, gift or removal larger than the balance is refused.
- Servers that share Economy's database share balances.

---

## Where credits come from

| Source | Set by |
|--------|--------|
| Starting balance | [`StartingBalance`](#starting-balance) |
| A timer | [`TimedIncome`](#timed-income) |
| Kills, assists, MVPs and wins | [Shop_Rewards](Module-Rewards) |
| A coin toss | [Shop_Coinflip](Module-Coinflip) |
| Selling an item | [Items](Items#selling) |
| Another player | [`!giftcredits`](#gifting) |
| An admin | [`!givecredits`](#admin-adjustments) |

---

## Starting balance

A joining player whose balance is below `Credits.StartingBalance` is raised to it — not given it on top.

With `GrantStartingBalanceOncePerPlayer` on, that happens at a player's first join only; a Cookies key marks them as done. Off, it happens at every join and before every timed-income payout, so a balance never stays below `StartingBalance`.

`StartingBalance` 500 with the flag off: a player who spent down to 120 has 500 again at their next join.

---

## Timed income

Every `IntervalSeconds`, each player on the server — spectators included, bots not — gets `AmountPerInterval` credits. It needs `Enabled` on and an amount above `0`.

`AmountPerInterval` 10 every `300` seconds pays 120 credits an hour.

The timer restarts on `!shopcorereload`. Timed income and the starting balance are not recorded in the [ledger](Storage#ledger).

---

## Gifting

`!giftcredits <target> <amount>` moves credits from you to a player on the server — [Commands](Commands#admin-commands) for targets.

| Refused when | Message |
|--------------|---------|
| `Transfer.Enabled` is `false` | `Credit gifting is disabled.` |
| The target is you, with `AllowSelfTransfer` off | `You cannot gift credits to yourself.` |
| Below `Transfer.MinimumAmount` | `Minimum transfer amount is <n>.` |
| More than you have | `Not enough credits for gift. Need <n>.` |

The receiver is told unless `NotifyReceiver` is off.

---

## Admin adjustments

`!givecredits` and `!removecredits` change a balance — [Commands](Commands#admin-commands). The player is told who did it, or `Console`, unless `AdminAdjustments.NotifyTargetPlayer` is off.

`!removecredits` for more than the player has takes all of it; with `ClampRemovalToAvailableBalance` off it is refused. A player at `0` has nothing to remove.

Neither reaches a player who is offline.

---

## Related settings

In [`shopcore.jsonc`](Configuration#credits):

| Setting | Effect |
|---------|--------|
| `Credits.WalletName` | Which Economy wallet holds the credits |
| `Credits.StartingBalance`, `GrantStartingBalanceOncePerPlayer`, `NotifyWhenStartingBalanceApplied` | Starting balance |
| `Credits.TimedIncome.*` | Timed income |
| `Credits.Transfer.*` | Gifting |
| `Credits.AdminAdjustments.*` | Admin give and remove |
| `Commands.GiftCredits`, `Commands.Admin.*` | The command names |
