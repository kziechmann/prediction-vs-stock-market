# Candidates for analyst review — 2026-12-20T22:51:00.356157Z

Each row's `key` is what analysis/notes.json uses. Prob/edge in probability points.

## Themes (sector-wide; ranked first by preference)

| key | theme | ETF | window | implied | ETF vs SPY | priced in | score | top markets |
|---|---|---|---|---|---|---|---|---|
| `theme:chips_china` | Chip export controls & semiconductor tariffs | SMH | 7d | -2.2% | +2.4% | 0% | 0.87 | [Will chip export restrictions become U.S. law before Jan 1, ](https://kalshi.com/markets/kxchipexportlaw) +21%; [Will AI-chip export licensing become law this year?](https://polymarket.com/event/which-bills-will-become-law-in-2026) +13%; [Will legislation that subjects covered AI-chip exports to ma](https://kalshi.com/markets/kxbills) +10% |
| `theme:oil_supply` | Oil supply shocks | XLE | 7d | -0.9% | +1.1% | 0% | 0.18 | [Will 22+ ships transit the Strait of Hormuz week of December](https://polymarket.com/event/ship-traffic-through-the-strait-of-hormuz-week-of-december-14) +29%; [Will the minimum WTI front month settle price reach $65 by D](https://kalshi.com/markets/kxwtimin) -7% |
| `theme:defense` | Defense spending & war risk | ITA | 7d | -0.4% | -2.7% | 100% | 0.00 | [Ukraine peace referendum scheduled by June 30, 2027?](https://polymarket.com/event/ukraine-calls-a-referendum-on-peace-deal-with-russia-by-january-31) +8%; [Will legislation designated as, or substantively serving as,](https://kalshi.com/markets/kxndaa) -43% |
| `theme:cannabis` | Cannabis rescheduling & banking | MSOS | 7d | -5.6% | -23.2% | 100% | 0.00 | [When will marijuana be rescheduled? — Before Jan 1, 2028](https://kalshi.com/markets/kxmjschedule) -22% |

## Flagged opportunities

Score = base × horizon weight × theme boost. Short-dated rows are down-weighted unless the delta is very large (exempt).

| # | key | ticker | signal | question | prob | Δ odds | stock abn | model / gap | score (base×hz×boost) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `kalshi:KXCOMPANYACTIONMERGER-27-27JAN16` | TSLA | event/mna | [Will Tesla or SpaceX announce a definitive, binding agreement for Tesla to acquire SpaceX, SpaceX to acquire T](https://kalshi.com/markets/kxcompanyactionmerger) | 2% | -69.5% (30d) | +2.5% | gap -7.0%, 0% priced | 3.83 (3.83×1.00×1.00, exempt) |
| 2 | `polymarket:3585431` | TSLA | event/mna | [Tesla and SpaceX merger officially announced by February 28, 2027?](https://polymarket.com/event/tesla-and-spacex-merger-officially-announced-by-june-30) | 6% | -51.6% (30d) | +2.5% | gap -5.2%, 0% priced | 3.40 (3.40×1.00×1.00, exempt) |
| 3 | `polymarket:4662700` | CRWV | event/bankruptcy | [Will CoreWeave announce bankruptcy by December 31, 2028?](https://polymarket.com/event/coreweave-announces-bankruptcy-by) | 30% | +8.0% (30d) | +26.9% | gap -3.2%, 0% priced | 2.03 (1.77×1.15×1.00) |
| 4 | `theme:chips_china` | SMH | theme/theme | [Chip export controls & semiconductor tariffs](https://kalshi.com/markets/kxchipexportlaw) | 52% | +21.0% (7d) | +2.4% | gap -2.2%, 0% priced | 0.87 (1.29×0.50×1.35) |

Readings:

- **#1 TSLA** — Odds fell 70 pts over 30 days; at ~10% impact that implies -6.9% for TSLA. It moved +2.5% vs the market, so about 0% looks priced in. → Short bias on TSLA for the unpriced 6.9%
- **#2 TSLA** — Odds fell 52 pts over 30 days; at ~10% impact that implies -5.2% for TSLA. It moved +2.5% vs the market, so about 0% looks priced in. → Short bias on TSLA for the unpriced 5.2%
- **#3 CRWV** — Odds rose 8 pts over 30 days; at ~40% impact that implies -3.2% for CRWV. It moved +26.9% vs the market, so about 0% looks priced in. → Short bias on CRWV for the unpriced 3.2%
- **#4 SMH** — 3 markets on chip export controls & semiconductor tariffs moved over a week; netted together they imply -2.2% for SMH (Semiconductors). SMH moved +2.4% vs the market, so about 0% looks priced in. → Short SMH or the semiconductors basket for the unpriced 2.2%

## Big odds moves that need a direction call

| key | ticker | category | question | prob | Δ odds | stock abn |
|---|---|---|---|---|---|---|
| `kalshi:KXCOMPANYACTIONMERGER-27-26DEC25` | TSLA | mna | [Will Tesla or SpaceX announce a definitive, binding agreement for Tesla to acquire SpaceX, SpaceX to acquire T](https://kalshi.com/markets/kxcompanyactionmerger) | 1% | -48.0% (30d) | +2.5% |
| `kalshi:KXCOMPANYACTIONMERGER-27-26DEC25` | SPCX | mna | [Will Tesla or SpaceX announce a definitive, binding agreement for Tesla to acquire SpaceX, SpaceX to acquire T](https://kalshi.com/markets/kxcompanyactionmerger) | 1% | -48.0% (30d) | +11.3% |
| `polymarket:7150910` | TTWO | product | [Will Take-Two report between 30 million and 33 million GTA VI units sold before 2027?](https://polymarket.com/event/how-many-gta-vi-units-sold-reported-before-2027) | 81% | +64.6% (30d) | -2.3% |
| `polymarket:7096708` | NVDA | other | [Nvidia hit with a BIS export-control penalty by March 31, 2027?](https://polymarket.com/event/nvidia-hit-with-a-bis-export-control-penalty-by) | 15% | -9.5% (30d) | -1.1% |
| `kalshi:KXOAIHARDWARE-27-NECKLACE` | MSFT | product | [What kind of device will Jony Ive and OpenAI announce? — Necklace](https://kalshi.com/markets/kxoaihardware) | 1% | -10.0% (30d) | -12.7% |
| `polymarket:7706413` | NVDA | mna | [Will Nvidia acquire or acquihire an AI lab before 2028?](https://polymarket.com/event/which-big-tech-companies-will-acquire-or-acquihire-an-ai-lab-before-2028) | 70% | +5.0% (7d) | +2.9% |
| `polymarket:5176781` | ANT | other | [Will Anthropic have the #1 AI model at the end of December 2026?](https://polymarket.com/event/which-company-has-1-ai-model-end-of-december-2026-style-control-on) | 18% | +12.7% (7d) | +24.3% |
| `polymarket:6999518` | NVDA | other | [Will 6 Jensen Huang affairs be reported by December 31?](https://polymarket.com/event/how-many-jensen-huang-affairs-will-be-reported-by-december-31) | 8% | +6.2% (7d) | +2.9% |
| `polymarket:5374008` | ANT | other | [Will Anthropic have a #1 AI model by December 31, 2026?](https://polymarket.com/event/which-companies-will-have-a-1-ai-model-by-december-31) | 16% | +8.0% (7d) | +24.3% |

## Big movers with no company or theme link (possible new trends)

Skim for anything with a stock-market angle; add a theme to themes.json if it recurs.

| question | prob | Δ7d | Δ30d | volume | tags |
|---|---|---|---|---|---|
| [Will there be at least 10000 measles cases in the U.S. in 2026?](https://polymarket.com/event/measles-cases-in-us-in-2026) | 89% | +23.2% | +82.8% | 6,612,419 | Rewards 20, 4.5, 50, Climate & Science, Weather |
| [AI labs announce 2 Millennium solutions in 2026?](https://polymarket.com/event/how-many-more-millennium-prize-problems-will-ai-solve-in-2026) | 78% | +68.2% | +59.1% | 277,159 | AI, Math, Tech |
| [Will Avengers: Doomsday be the top grossing movie of 2026?](https://polymarket.com/event/highest-grossing-movie-in-2026) | 0% | -49.9% | -9.2% | 6,290,616 | Rewards 20, 4.5, 50, The Odyssey, Culture |
| [Will the average Ornn H200 rental price in December 2026 be above $6.00?](https://polymarket.com/event/h200-average-rental-price-in-december-2026) | 6% | -56.0% | — | 959,513 | AI, H200, Ornn |
| [Robert Downey Jr. as Iron Man?](https://polymarket.com/event/which-characters-will-appear-in-avengers-doomsday) | 100% | +59.5% | — | 403,518 | Movies, Culture, Avengers: Doomsday |
| [Will the average Ornn H100 rental price in December 2026 be above $2.90?](https://polymarket.com/event/h100-average-rental-price-in-december-2026) | 6% | -54.6% | — | 1,074,271 | AI, H100, Ornn |
| [Will Spider-Man: Brand New Day be the top grossing movie of 2026?](https://polymarket.com/event/highest-grossing-movie-in-2026) | 99% | +49.8% | +9.8% | 4,146,302 | Rewards 20, 4.5, 50, The Odyssey, Culture |
| [Will the average Ornn H100 rental price in December 2026 be above $2.80?](https://polymarket.com/event/h100-average-rental-price-in-december-2026) | 30% | -56.5% | — | 548,052 | AI, H100, Ornn |
| [Will Avengers: Doomsday have the best domestic opening week in 2026?](https://polymarket.com/event/which-movie-has-biggest-opening-week-in-2026) | 42% | -53.0% | -45.6% | 363,047 | Movies, Culture, The Odyssey |
| [Will Spider-Man: Brand New Day have the best domestic opening week in 2026?](https://polymarket.com/event/which-movie-has-biggest-opening-week-in-2026) | 57% | +53.2% | +45.4% | 283,681 | Movies, Culture, The Odyssey |
| [Wizards vs. Nets](https://polymarket.com/event/nba-was-bkn-2026-12-20) | 0% | -46.5% | — | 1,699,550 | Sports, NBA, Games |
| [Will Clavicular wear a Yarmulke in 2026?](https://polymarket.com/event/will-clavicular-wear-a-yarmulke-in-2026-20260710172344899) | 9% | -7.0% | -51.0% | 257,922 | Jews, Israel, Culture |
| [Will the average Ornn B200 rental price in December 2026 be above $8.40?](https://polymarket.com/event/b200-average-rental-price-in-december-2026) | 22% | -49.0% | — | 331,909 | AI, B200, Ornn |
| [Brie Larson as Captain Marvel?](https://polymarket.com/event/which-characters-will-appear-in-avengers-doomsday) | 100% | +40.5% | +44.0% | 454,766 | Movies, Culture, Avengers: Doomsday |
| [Will the average Ornn B200 rental price in December 2026 be above $8.60?](https://polymarket.com/event/b200-average-rental-price-in-december-2026) | 4% | -43.5% | — | 413,405 | AI, B200, Ornn |
| [Will the Fed increase interest rates by 25 bps after the January 2027 meeting?](https://polymarket.com/event/fed-decision-in-january-20260729233815502) | 86% | +8.0% | +34.0% | 6,176,907 | Fed, fomc, Trump |
| [Israel x Iran ceasefire continues through December 31?](https://polymarket.com/event/israel-x-iran-ceasefire-continues-throughptptpt-20260716224448963) | 94% | +1.0% | +31.0% | 5,609,468 | Iran, Israel, Geopolitics |
| [Will there be no change in Fed interest rates after the January 2027 meeting?](https://polymarket.com/event/fed-decision-in-january-20260729233815502) | 14% | -7.0% | -31.0% | 4,858,232 | Fed, fomc, Trump |
| [Will the average Ornn H200 rental price in December 2026 be above $6.25?](https://polymarket.com/event/h200-average-rental-price-in-december-2026) | 2% | -33.7% | — | 969,814 | AI, H200, Ornn |
| [Government shutdown by December 31?](https://polymarket.com/event/government-shutdown-by) | 0% | -0.1% | -35.2% | 489,978 | house, Senate, Congress |
