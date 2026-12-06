# Candidates for analyst review — 2026-12-06T22:50:00.245782Z

Each row's `key` is what analysis/notes.json uses. Prob/edge in probability points.

## Themes (sector-wide; ranked first by preference)

| key | theme | ETF | window | implied | ETF vs SPY | priced in | score | top markets |
|---|---|---|---|---|---|---|---|---|
| `theme:oil_supply` | Oil supply shocks | XLE | 7d | +0.7% | +2.0% | 100% | 0.00 | [Will the price of WTI oil be above 90 on December 31, 2026 a](https://kalshi.com/markets/kxwtidiry) +14%; [Will there be more than 10 transit calls through the Strait ](https://kalshi.com/markets/kxhormuzweekly) +12%; [Strait of Hormuz traffic returns to normal by June 30, 2027?](https://polymarket.com/event/strait-of-hormuz-traffic-returns-to-normal-byptptpt) -8% |
| `theme:crypto_policy` | Crypto legislation & regulation | BITQ | 7d | -0.3% | -6.5% | 100% | 0.00 | [Will crypto market structure legislation become law before J](https://kalshi.com/markets/kxcryptostructure) -6% |
| `theme:defense` | Defense spending & war risk | ITA | 7d | +0.9% | +4.0% | 100% | 0.00 | [Russia x Ukraine energy ceasefire agreement by June 30, 2027](https://polymarket.com/event/russia-x-ukraine-energy-ceasefire-agreement-by) -16%; [Russia x Ukraine ceasefire by December 31, 2027?](https://polymarket.com/event/russia-x-ukraine-ceasefire-by) -13% |

## Flagged opportunities

Score = base × horizon weight × theme boost. Short-dated rows are down-weighted unless the delta is very large (exempt).

| # | key | ticker | signal | question | prob | Δ odds | stock abn | model / gap | score (base×hz×boost) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `kalshi:KXCOMPANYACTIONMERGER-27-27APR01` | SPCX | event/mna | [Will Tesla or SpaceX announce a definitive, binding agreement for Tesla to acquire SpaceX, SpaceX to acquire T](https://kalshi.com/markets/kxcompanyactionmerger) | 91% | +46.0% (30d) | +0.3% | gap -1.8%, 0% priced | 1.18 (1.15×1.03×1.00) |
| 2 | `polymarket:3585431` | SPCX | event/mna | [Tesla and SpaceX merger officially announced by February 28, 2027?](https://polymarket.com/event/tesla-and-spacex-merger-officially-announced-by-june-30) | 85% | +51.5% (30d) | +0.3% | gap -2.1%, 0% priced | 1.11 (1.15×0.97×1.00) |

Readings:

- **#1 SPCX** — Odds rose 46 pts over 30 days; at ~4% impact that implies -1.8% for SPCX. It moved +0.3% vs the market, so about 0% looks priced in. → Short bias on SPCX for the unpriced 1.8%
- **#2 SPCX** — Odds rose 52 pts over 30 days; at ~4% impact that implies -2.1% for SPCX. It moved +0.3% vs the market, so about 0% looks priced in. → Short bias on SPCX for the unpriced 2.1%

## Big odds moves that need a direction call

| key | ticker | category | question | prob | Δ odds | stock abn |
|---|---|---|---|---|---|---|
| `polymarket:5456804` | SPCX | other | [SpaceX becomes a US mobile carrier by June 30, 2027?](https://polymarket.com/event/spacex-becomes-a-us-mobile-carrier-by) | 20% | -5.0% (7d) | -1.1% |
| `polymarket:7359119` | WULF | product | [Will TeraWulf (WULF) get a credit rating downgrade before 2028?](https://polymarket.com/event/which-ai-companies-get-a-credit-downgrade-before-2028) | 29% | -5.5% (7d) | +2.5% |
| `polymarket:5374008` | ANT | other | [Will Anthropic have a #1 AI model by December 31, 2026?](https://polymarket.com/event/which-companies-will-have-a-1-ai-model-by-december-31) | 18% | -8.5% (7d) | +37.2% |
| `polymarket:5176985` | ANT | other | [Will Anthropic be the second-best AI lab at the end of December 2026?](https://polymarket.com/event/second-best-ai-lab-end-of-december-2026) | 73% | +6.5% (7d) | +37.2% |
| `polymarket:5176781` | ANT | other | [Will Anthropic have the #1 AI model at the end of December 2026?](https://polymarket.com/event/which-company-has-1-ai-model-end-of-december-2026-style-control-on) | 11% | -5.9% (7d) | +37.2% |

## Big movers with no company or theme link (possible new trends)

Skim for anything with a stock-market angle; add a theme to themes.json if it recurs.

| question | prob | Δ7d | Δ30d | volume | tags |
|---|---|---|---|---|---|
| [US x Iran Effective Ceasefire by November 22?](https://polymarket.com/event/us-x-iran-effective-ceasefire-begins-by-2-week-pause-20261108) | 0% | -86.5% | — | 1,990,042 | Iran, Politics, ceasefire |
| [Will Benjamin Netanyahu be the next leader out before 2027?](https://polymarket.com/event/next-leader-out-of-power-before-2027-no-starmer-or-petro-20260630194619406) | 90% | +14.0% | +63.5% | 929,353 | Starmer, Politics, Geopolitics |
| [Will there be at least 7500 measles cases in the U.S. in 2026?](https://polymarket.com/event/measles-cases-in-us-in-2026) | 94% | +21.2% | +67.2% | 400,246 | Rewards 20, 4.5, 50, Climate & Science, Weather |
| [Will Bitcoin dip to $40,000 by December 31, 2026?](https://polymarket.com/event/what-price-will-bitcoin-hit-before-2027) | 52% | +44.0% | +50.3% | 5,825,616 | Bitcoin, Yearly, Hit Price |
| [Netanyahu out by end of 2026?](https://polymarket.com/event/netanyahu-out-before-2027) | 90% | +5.0% | +51.0% | 3,839,063 | Geopolitics, World, Middle East |
| [Next Israeli government formed by December 31, 2026?](https://polymarket.com/event/next-israeli-government-formed-by) | 92% | +17.5% | +60.0% | 374,332 | World, Israel, Politics |
| [Will Jeremiah Smith win the 2026 Heisman Trophy?](https://polymarket.com/event/ncaa-football-2026-heisman-award-winner-20260731185656435) | 93% | -0.7% | +55.9% | 622,391 | CFB, NCAAF, sport |
| [Will no listed leader be out before 2027?](https://polymarket.com/event/next-leader-out-of-power-before-2027-no-starmer-or-petro-20260630194619406) | 7% | -11.0% | -49.5% | 595,810 | Starmer, Politics, Geopolitics |
| [Bills vs. Patriots](https://polymarket.com/event/nfl-buf-ne-2026-12-06) | 38% | -47.5% | — | 614,958 | Sports, NFL, Games |
| [Israel x Iran ceasefire continues through December 15?](https://polymarket.com/event/israel-x-iran-ceasefire-continues-throughptptpt-20260716224448963) | 94% | +4.5% | +43.0% | 2,210,015 | Iran, Israel, Geopolitics |
| [Will the average Ornn B200 rental price in December 2026 be above $9.00?](https://polymarket.com/event/b200-average-rental-price-in-december-2026) | 20% | -46.0% | — | 804,111 | AI, B200, Ornn |
| [Will the average Ornn B200 rental price in December 2026 be above $9.20?](https://polymarket.com/event/b200-average-rental-price-in-december-2026) | 16% | -43.0% | — | 581,810 | AI, B200, Ornn |
| [Israel x Iran ceasefire continues through December 31?](https://polymarket.com/event/israel-x-iran-ceasefire-continues-throughptptpt-20260716224448963) | 83% | +5.5% | +36.5% | 4,627,772 | Iran, Israel, Geopolitics |
| [Will Predict.fun launch a token by December 31, 2026?](https://polymarket.com/event/will-predictfun-launch-a-token-by) | 54% | -3.0% | -39.8% | 922,640 | Crypto, token launch, Pre-Market |
| [US announces end of Iranian blockade by December 31, 2026?](https://polymarket.com/event/us-announces-end-of-iranian-blockade-byptptpt-20260713152715080) | 7% | -5.6% | -33.8% | 7,669,371 | Iran, Trump, Blockade |
| [AI lab announces Riemann Hypothesis solution next?](https://polymarket.com/event/which-millennium-prize-problem-will-ai-solve-next) | 28% | -40.6% | +24.9% | 485,760 | AI, Math, Tech |
| [Will Hibachi launch a token by December 31, 2026?](https://polymarket.com/event/will-hibachi-launch-a-token-by) | 6% | -5.0% | -42.0% | 288,541 | Crypto, Pre-Market, token launch |
| [Next US-Iran senior diplomatic meeting by December 31, 2026?](https://polymarket.com/event/next-us-iran-senior-diplomatic-meeting-byptptpt) | 6% | -7.5% | -38.0% | 1,063,714 | Iran, meet, Trump |
| [Pete Hegseth impeached by December 31, 2026?](https://polymarket.com/event/pete-hegseth-impeached-by-june-30) | 1% | -0.4% | -39.1% | 703,082 | Politics, Post Election, Cabinet Shakeup |
| [Will the Fed increase interest rates by 25 bps after the January 2027 meeting?](https://polymarket.com/event/fed-decision-in-january-20260729233815502) | 54% | — | +35.0% | 1,963,338 | Fed, fomc, Trump |
