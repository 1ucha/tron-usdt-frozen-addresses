<a name="zh"></a>
# 波场 USDT 冻结地址完整名单

[English ↓](#english)

泰达公司（Tether）在波场上冻结（拉黑）过的每一个 USDT 地址，从 2020-06-26 第一笔冻结到今天，都在一个表格文件里。每行写明：什么时候冻结、是哪笔交易冻结的、地址里有多少 USDT、后来有没有被销毁或解冻。

每天更新一次。由 [1U查黑U](https://1ucha.com/) 维护：免费查波场地址有没有收过黑U，不用注册、不连钱包。

## 最新数字

这份数据里最新一笔冻结：2027-01-02（UTC 时间）。

| | |
|---|---:|
| 被冻结过的地址 | **9,790** |
| 目前仍在黑名单上 | 8,779 |
| 已解冻、目前不在黑名单上 | 1,011 |
| 资金已被泰达销毁 | 1,314 个地址，累计 1,175,285,398 USDT |
| 冻结中、未被销毁的地址里的 USDT | 3,620,294,529 |

## 文件

| 文件 | 内容 |
|---|---|
| [`data/frozen-addresses.csv`](data/frozen-addresses.csv) | 每个地址一行，最早冻结的排在前面 |
| [`data/monthly.csv`](data/monthly.csv) | 按月（UTC）统计：冻结的地址数、解冻的地址数、被销毁资金的地址数、销毁的 USDT。每一次销毁都算在发生的那个月 |

### `frozen-addresses.csv` 各列

| 列 | 含义 |
|---|---|
| `address` | 波场地址 |
| `status` | `frozen`：在黑名单上，资金未被销毁。`destroyed`：在黑名单上，资金已被泰达销毁。`unfrozen`：已从黑名单移除（其中个别在解冻前被销毁过资金，所以也有 `destroyed_at`） |
| `frozen_at` | 冻结时间（UTC） |
| `freeze_tx` | 冻结它的那笔交易，可在任何波场浏览器里查到 |
| `usdt_held` | 下一列那个时间点地址里的 USDT，只有 `frozen` 的行才有。余额只读一次，在冻结后不久；2026 年 12 月 26 日之前冻结的，是在 2026 年 12 月下旬读的。被冻结的地址转不出 USDT，但还能收，所以今天的余额可能更高 |
| `usdt_held_checked_at` | 读取这个余额的时间（UTC） |
| `destroyed_at` | 泰达销毁资金的时间（UTC）。销毁过不止一次的，是最近那次 |
| `usdt_destroyed` | 这次冻结以来销毁了多少，每次销毁加在一起 |
| `unfrozen_at` | 从黑名单移除的时间（UTC） |

## 数据从哪来

USDT 在波场上的合约（`TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`）每次冻结一个地址（`AddedBlackList`）、解冻一个地址（`RemovedBlackList`）、销毁冻结资金（`DestroyedBlackFunds`），都会在链上留下一条公开记录。这份数据就是从链上读出来的这些记录。每一笔冻结都可以拿 `freeze_tx` 那笔交易去核对。

## 局限

- 只有波场。泰达在每条链上各有一份黑名单。
- 每个地址一行。冻结后解冻、又再次冻结的，只显示最近一次冻结，上面的数字里也只算一个。
- 刚冻结的地址，`usdt_held` 会空一小段时间，等读到余额后补上。
- 这里只记录泰达在链上做了什么，不说明冻结原因，也不是法律意见。

## 相关页面

- 免费查波场地址：https://1ucha.com/
- 按日、月、年看冻结数据：https://1ucha.com/frozen/
- 大额冻结：https://1ucha.com/frozen/big
- 怎么判断：https://1ucha.com/how

## 许可

[CC BY 4.0](LICENSE)。可以自由使用、画图、转载，请注明"1U查黑U（1ucha.com）"并链接到 https://1ucha.com/frozen/ 。

---

<a name="english"></a>
# TRON USDT frozen addresses: the full list

[中文 ↑](#zh)

Every TRON address that Tether has frozen (blacklisted) for USDT, from the first freeze on 2020-06-26 to today, in one CSV file. Each row gives the time of the freeze, the transaction that did it, how much USDT the address holds, and whether the funds were later destroyed or the address unfrozen.

Updated once a day. Maintained by [1UCha](https://1ucha.com/en/), a free checker for tainted USDT on TRON: no sign-up, no wallet connection.

## Latest numbers

Latest freeze in this copy: 2027-01-02 (UTC).

| | |
|---|---:|
| Addresses frozen at any time | **9,790** |
| Still on the blacklist | 8,779 |
| Unfrozen, and not on the blacklist now | 1,011 |
| Funds destroyed by Tether | 1,314 addresses, 1,175,285,398 USDT in total |
| USDT in addresses that are frozen and not destroyed | 3,620,294,529 |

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
