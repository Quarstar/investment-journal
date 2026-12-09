# My picks vs the plan · paper race from 15 Oct 2026

A paper portfolio of ten stocks I picked on my own judgment, with no battles, rules or gates, raced against the rules-based plan. Nothing in it is real money. The point is to find out whether my instinct beats the process, or the other way round, before I give either one more weight.

> Personal record, not financial advice.

## The two books

**My picks** (chosen Thu 15 Oct 2026, 10:48 UK, before the US open): equal weight, 10% each, fully invested, no cash.

| Ticker | Company | Weight | Entry (15 Oct close) |
|---|---|---|---|
| VST | Vistra | 10% | $154.17 |
| IREN | IREN | 10% | $30.39 |
| NBIS | Nebius | 10% | $188.41 |
| IONQ | IonQ | 10% | $34.35 |
| MCD | McDonald's | 10% | $242.50 |
| UBER | Uber | 10% | $71.27 |
| NFLX | Netflix | 10% | $72.61 |
| SOFI | SoFi | 10% | $15.09 |
| MU | Micron | 10% | $931.24 |
| LLY | Eli Lilly | 10% | $1,251.61 |

**The plan** (Option F, January 2027 weights from the [target portfolio](plans/target-portfolio.md)), set up on paper at the same close as if it were already built:

| Holding | Weight | | Holding | Weight |
|---|---|---|---|---|
| VST | 12% | | UNP | 5% |
| TSM | 12% | | NU | 4% |
| NEE | 9% | | XLVP (health care) | 12% |
| NVDA | 9% | | VUKG (FTSE 100) | 6% |
| GOOGL | 8% | | IREN (swing) | 1% |
| | | | Cash | 22% |

**Plan and benchmark entry prices (15 Oct 2026 close, locked 22:16 UK):** VST $154.17 · TSM $422.25 · NEE $78.96 · NVDA $217.23 · GOOGL $349.22 · UNP $288.71 · NU $14.73 · XLVP via XLV $177.19 (same S&P 500 Health Care index; no readable XLVP close) · VUKG £58.16 *provisional* (Trading 212 position value at 12:04 UK; no readable close, to be replaced by the verified close) · IREN $30.39 · QQQ $728.00. All closes from the stockanalysis.com history pages, marked "At close: Oct 15, 2026, 4:00 PM EDT"; full table in [`data/shadow_prices.csv`](data/shadow_prices.csv).

**The real book's starting value:** set from the four account totals at the 15 Oct close, read at 10:08 UK on 16 Oct before the US open (cash reserved for the open TSM limit counted as cash). The £ figure stays in the private, git-ignored folder; only the index is published.

**The real book** (added 15 Oct, 15:43, at my request): my actual portfolio across all four accounts, as it really is, with the real cash, the real exits and the real gate buys. Indexed to 100 at the same 15 Oct close, so all books start with **the same amount of money**, the real book's value on that day. Its return is measured time-weighted: new money in (wages, student finance) is taken out of the calculation, so deposits don't count as performance.

**Benchmark:** QQQ from the same close.

**My call on this race:** my picks beat the real book by a big margin by 6 months. Logged as [Prediction 2](predictions.md), with the test fixed before the entry prices are known.

## Rules (fixed 15 Oct 2026, before the entry prices are known)

1. **Entry:** every name at its **15 Oct 2026 regular-session close**, in its own currency. Both books start at 100.
2. **No changes.** Buy and hold, no rebalancing, no swaps. If I want to change my picks, the change is logged here with the date and the price, like a real trade, and the old book keeps running as well.
3. **Simplifications, same for both books:** dividends ignored, no fees, no FX (each holding's return in its own currency), cash earns 0%. Cash at 0% understates the plan slightly; FX is ignored because the real book is in pounds and that's the same for both.
4. **Updated every Wednesday** at the previous US close (Tuesday's), alongside the review: value of each book, week change, total change, and the worst fall from a high so far. The real book's value comes from the four account totals at that close, net of any money paid in that week.
5. **The verdict is at fixed dates, not weekly:** 3 months (Wed 13 Jan 2027), 6 months (Wed 14 Apr 2027) and **1 year (Wed 13 Oct 2027), which is the one that counts**. One week of a ten-stock book is noise; a year is the shortest window that says anything.
6. **Scored on two things, both written down at each checkpoint:**
   - **Return:** which book is higher.
   - **Return for the risk taken:** each book's return divided by its worst fall from a high. My picks are fully invested and carry several of the most volatile names on the market (IONQ, NBIS, IREN, SOFI); the plan holds 22% cash and 18% in defensive funds. In a rising market my picks should win on return almost automatically, so the first line alone wouldn't tell me anything. If my picks win on both, the process should change.

## What this also tests

Four of my ten picks are names the [slot battles](plans/2026-10-13-slot-battles.md) ranked below the plan's choice: MU (lost the chips battle to NVDA and TSM), UBER (failed as an anchor, 54% of resampled years), NBIS (left the core) and VST (the same in both books). So the race also tests whether the battles picked the right names, not just whether instinct beats rules.

## Weekly log

| Wednesday | Prices at | My picks | Real book | Plan | QQQ | Picks' worst fall | Real book's worst fall | Plan's worst fall | Note |
|---|---|---|---|---|---|---|---|---|---|
| 15 Oct 2026 | 15 Oct close | 100.0 | 100.0 | 100.0 | 100.0 | 0% | 0% | 0% | start |
| 21 Oct 2026 | 20 Oct close | 95.6 | 97.3 | 99.6 | 98.6 | −4.6% | −2.8% | −0.8% | Week 1. Picks: IREN −12.4%, NBIS −9.0%, IONQ −9.0%, LLY +2.6%, MCD +1.7%. Real book: no deposits (to confirm); XLVP's 16 Oct close derived from XLV. Worst falls from the 15/16/20 Oct closes only |
| 28 Oct 2026 | 27 Oct close | 96.4 | 98.8 | 99.1 | 99.1 | −7.4% | −2.7% | −2.1% | Week 2. Picks: NFLX −13.9%, IREN −9.7%, NBIS −9.5%; SOFI +8.7%, MCD +2.9%. Real book: no outside money in (pay still in the current account); the IONQ buy and a Revolut → T212 transfer are internal. Revolut's cash line excludes the cash held by the resting 3-share $148 NBIS order; it's counted here, as the TSM reservation is. Worst falls from the daily closes 21–27 Oct plus the earlier weekly points |
| 4 Nov 2026 | 3 Nov close | 94.4 | ~95.0–95.9 (provisional) | 96.6 | 94.1 | −8.2% | ~−5% | −4.3% | Week 3 (picks back-filled 11 Nov from the agent's UBER, NFLX and LLY closes). Real book: the range is the Monzo ISA |
| 11 Nov 2026 | 10 Nov close | **92.6** | **~90.9** (provisional) | **94.8** | 92.7 | −13.9% | ~−9.1% | −7.9% | Week 4. The plan leads; my picks and QQQ are level; **the real book is last**, ~4 points behind the plan it was meant to follow (heavier in NBIS, NVDA and TSM; lighter in health care). Real book: no outside money assumed in or out; Monzo excluded |
| 18 Nov 2026 | 17 Nov close | **84.0** | **~85.6** (provisional) | **92.2** | 90.2 | −16.0% | ~−14.4% | −8.1% | Week 5. **The plan leads by ~7 points; my picks are now last.** Picks: IONQ −29.0%, NBIS −20.9%, IREN −19.9%, SOFI −12.8%; LLY −1.2%, MU −1.8%, UBER −1.8%. Real book: NVDA −8.0%, TSM −9.3%, NBIS −20.9%, then the 17 Nov switch to high growth (NEE out; NVDA, TSM and NBIS added) at the close. No outside money assumed in or out; Monzo excluded. Plan: VUKG at the 16 Nov close |
| 25 Nov 2026 | 25 Nov close | **78.9** | **~76.4** (corrected 3 Dec: a deposit, details private, taken out) | **90.6** | 87.1 | −24.9% | ~−20.4% (Wednesday readings; the 20 Nov low was deeper) | −13.1% | Week 6, a Wednesday-to-Wednesday week. The worst week for the Nasdaq since 2020 (Fri 20 Nov), then NVDA +31.5% on Mon 23 Nov (Huang reinstated), then the chip rout again. **Plan leads the real book by ~14 points** (corrected). Picks: NBIS −19.9%, IREN −18.7%, MU −15.6%; MCD +2.8%. Real book: further buys of NVDA and NBIS and three 3x leveraged products, all outside the rules; no outside money. Monzo excluded |
| 2 Dec 2026 | 2 Dec close | **85.0** | **~84.6** | **93.6** | 91.5 | −24.9% | ~−20.4% | −13.0% | Week 7, a relief week: NBIS +20.4%, IREN +26.5%, TSM +8.3%, GOOGL +6.8%. **Plan leads the real book by ~9 points** (~14 last week, corrected). A deposit and small withdrawals (details private) are taken out of the index so only performance counts. Real book: half the NBIS and most of the NVDA 3x positions sold (prices to confirm). Monzo excluded |
| 9 Dec 2026 | 9 Dec close | **84.8** | **~79.3** (±0.5, one cash figure unconfirmed) | **91.7** | 89.8 | −24.9% | ~−23.6% | −13.1% | Week 8. NVDA −12.5% on the week (10-Q delayed, control sign-offs withdrawn); Fed hiked 25bp. **Plan leads the real book by ~12 points.** Picks held up (MU, VST); the real book carries the most NVDA |
