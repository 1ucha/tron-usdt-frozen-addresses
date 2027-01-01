# TRON USDT frozen addresses: the full list

[中文说明](README.zh-CN.md)

Every TRON address that Tether has frozen (blacklisted) for USDT, from the first freeze on 2020-06-26 to today, in one CSV file. Each row gives the time of the freeze, the transaction that did it, how much USDT the address holds, and whether the funds were later destroyed or the address unfrozen.

Updated once a day. Maintained by [1UCha](https://1ucha.com/en/), a free checker for tainted USDT on TRON: no sign-up, no wallet connection.

## Latest numbers

Latest freeze in this copy: 2026-12-31 (UTC).

| | |
|---|---:|
| Addresses frozen at any time | **9,787** |
| Still on the blacklist | 8,776 |
| Unfrozen, and not on the blacklist now | 1,011 |
| Funds destroyed by Tether | 1,314 addresses, 1,175,285,398 USDT in total |
| USDT in addresses that are frozen and not destroyed | 3,619,475,993 |

## Files

| File | What is in it |
|---|---|
| [`data/frozen-addresses.csv`](data/frozen-addresses.csv) | One row per address, oldest freeze first |
| [`data/monthly.csv`](data/monthly.csv) | Per calendar month (UTC): addresses frozen, addresses unfrozen, addresses that had funds destroyed, and USDT destroyed. Every destroy event is counted in the month it happened |

### Columns of `frozen-addresses.csv`

| Column | Meaning |
|---|---|
| `address` | The TRON address |
| `status` | `frozen`: on the blacklist, funds not destroyed. `destroyed`: on the blacklist, Tether has destroyed the funds. `unfrozen`: removed from the blacklist (a few of these also had funds destroyed before the unfreeze, so they have `destroyed_at` too) |
| `frozen_at` | Time of the freeze, UTC |
| `freeze_tx` | The transaction that froze it. Look it up on any TRON explorer |
| `usdt_held` | USDT in the address at the time in the next column. Only for `frozen` rows. The balance is read once, soon after the freeze; for freezes before 26 December 2026 it was read in late December 2026. A frozen address cannot send USDT but can still receive it, so the balance today can be higher |
| `usdt_held_checked_at` | When we read that balance, UTC |
| `destroyed_at` | When Tether destroyed the funds, UTC. If it did so more than once, the latest time |
| `usdt_destroyed` | How much was destroyed since this freeze, all destroy events added together |
| `unfrozen_at` | When the address was removed from the blacklist, UTC |

## Where the data comes from

The USDT contract on TRON (`TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`) writes a public event every time Tether freezes an address (`AddedBlackList`), unfreezes one (`RemovedBlackList`) or destroys frozen funds (`DestroyedBlackFunds`). This dataset is those events, read from the chain. Anyone can check any freeze against the transaction in `freeze_tx`.

## Limits

- TRON only. Tether keeps a separate blacklist on every chain.
- One row per address. If an address was frozen, unfrozen and frozen again, the row shows the latest freeze, and the counts above count it once.
- A new freeze has an empty `usdt_held` for a short time, until the balance is read.
- The list records what Tether did on chain. It does not say why an address was frozen, and it is not legal advice.

## Related pages

- Check a TRON address for free: https://1ucha.com/en/
- Freeze data by day, month and year: https://1ucha.com/en/frozen/
- Large freezes: https://1ucha.com/en/frozen/big
- How the checker decides: https://1ucha.com/en/how

## License

[CC BY 4.0](LICENSE). Free to use, chart and republish. Please credit "1UCha (1ucha.com)" with a link to https://1ucha.com/en/frozen/.
