# Shop_Rewards

Credits for kills, headshots, assists, MVPs, round wins and match wins. **Kind: credits** — adds no items.

---

## Rewards

| Setting | Paid to | When |
|---------|---------|------|
| `Kill` | The killer | Every kill of another player, teammates and bots included |
| `Headshot` | The killer, on top of `Kill` | A headshot kill |
| `Assist` | The assister | Every assist |
| `MVP` | The round MVP | Round end |
| `RoundWon` | Every player on the winning team | Round end |
| `MatchWon` | Every player on the team that won the final round | Match end |

- `0` turns a reward off. A suicide pays nothing, and bots are never paid.
- Nothing pays with fewer than `MinPlayers` on the server, or during warmup with `DisableInWarmup` on. While either holds, every player is told so in chat at each round start.
- Each payout comes with a chat message, and is recorded in the [ledger](Storage#ledger).

A round with two kills, one of them a headshot, on the winning team pays 2 + 2 + 5 + 5 = 14 credits at the defaults.

---

## Configuration

`addons/swiftlys2/configs/plugins/ShopCore/modules/rewards_config.jsonc`. Edits apply on `!reloadmodulesconfig`.

```jsonc
{
  "Main": {
    "MinPlayers": 4,
    "DisableInWarmup": true,
    "UseCorePrefix": true,
    "Kill": 2,
    "Headshot": 5,
    "Assist": 1,
    "RoundWon": 5,
    "MatchWon": 10,
    "MVP": 15
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `MinPlayers` | `4` | Players on the server, bots included, before anything pays |
| `DisableInWarmup` | `true` | Pay nothing during warmup |
| `UseCorePrefix` | `true` | Chat prefix from ShopCore's translations. `false` = this module's own |
| `Kill` | `2` | Credits per kill |
| `Headshot` | `5` | Extra credits for a headshot kill |
| `Assist` | `1` | Credits per assist |
| `RoundWon` | `5` | Credits per round won |
| `MatchWon` | `10` | Credits per match won |
| `MVP` | `15` | Credits for the round MVP |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "Rewards are disabled. Minimum <n> players to enable it." at every round start | Fewer players than `MinPlayers` | Lower `MinPlayers`, or wait for players |
| "Rewards are disabled during warmup." at every round start | Warmup, with `DisableInWarmup` on | Expected |
| Team kills earn credits | `Kill` pays for any kill but a suicide | Expected |
