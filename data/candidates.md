# Candidates for analyst review — 2026-11-29T22:56:14.498511Z

Each row's `key` is what analysis/notes.json uses. Prob/edge in probability points.

## Themes (sector-wide; ranked first by preference)

| key | theme | ETF | window | implied | ETF vs SPY | priced in | score | top markets |
|---|---|---|---|---|---|---|---|---|
| `theme:oil_supply` | Oil supply shocks | XLE | 7d | +1.0% | +0.2% | 24% | 0.53 | [Will there be more than 13 transit calls through the Strait ](https://kalshi.com/markets/kxhormuzweekly) -19%; [Strait of Hormuz traffic returns to normal by December 31, 2](https://polymarket.com/event/strait-of-hormuz-traffic-returns-to-normal-byptptpt) -6% |
| `theme:defense` | Defense spending & war risk | ITA | 30d | +0.8% | +3.6% | 100% | 0.00 | [Russia x Ukraine ceasefire agreement by March 31, 2027?](https://polymarket.com/event/russia-x-ukraine-ceasefire-agreement-by) -11%; [Ukraine peace referendum scheduled by December 31?](https://polymarket.com/event/ukraine-calls-a-referendum-on-peace-deal-with-russia-by-january-31) -8%; [Russia x Ukraine ceasefire by December 31, 2026?](https://polymarket.com/event/russia-x-ukraine-ceasefire-by) -8% |
| `theme:crypto_policy` | Crypto legislation & regulation | BITQ | 30d | -0.7% | -13.5% | 100% | 0.00 | [Will a crypto market structure bill become law before Oct 1,](https://kalshi.com/markets/kxcryptostructure) -12% |

## Flagged opportunities

Score = base × horizon weight × theme boost. Short-dated rows are down-weighted unless the delta is very large (exempt).

| # | key | ticker | signal | question | prob | Δ odds | stock abn | model / gap | score (base×hz×boost) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `kalshi:KXCOMPANYACTIONMERGER-27-27APR01` | SPCX | event/mna | [Will Tesla or SpaceX announce a definitive, binding agreement for Tesla to acquire SpaceX, SpaceX to acquire T](https://kalshi.com/markets/kxcompanyactionmerger) | 82% | +50.5% (30d) | +7.1% | gap -2.0%, 0% priced | 1.29 (1.24×1.04×1.00) |

Readings:

- **#1 SPCX** — Odds rose 50 pts over 30 days; at ~4% impact that implies -2.0% for SPCX. It moved +7.1% vs the market, so about 0% looks priced in. → Short bias on SPCX for the unpriced 2.0%

## Big odds moves that need a direction call

| key | ticker | category | question | prob | Δ odds | stock abn |
|---|---|---|---|---|---|---|
| `kalshi:KXIPOOPENAI-27FEB01` | MSFT | corporate_action | [When will OpenAI IPO? — Before Feb 1, 2027](https://kalshi.com/markets/kxipoopenai) | 2% | -9.0% (30d) | -2.1% |
| `polymarket:3957123` | MSFT | corporate_action | [Will OpenAI IPO by June 30, 2027?](https://polymarket.com/event/openai-ipo-by) | 38% | -5.0% (7d) | -3.7% |
| `polymarket:6999517` | NVDA | other | [Will 5 Jensen Huang affairs be reported by December 31?](https://polymarket.com/event/how-many-jensen-huang-affairs-will-be-reported-by-december-31) | 12% | +5.5% (7d) | +5.9% |
| `polymarket:5176734` | MSFT | other | [Will OpenAI have the best Text-to-Image AI at the end of December 2026?](https://polymarket.com/event/which-company-has-the-best-text-to-image-ai-end-of-december-2026) | 77% | -8.5% (7d) | -3.7% |

## Big movers with no company or theme link (possible new trends)

Skim for anything with a stock-market angle; add a theme to themes.json if it recurs.

| question | prob | Δ7d | Δ30d | volume | tags |
|---|---|---|---|---|---|
| [Will Predict.fun launch a token by November 30, 2026?](https://polymarket.com/event/will-predictfun-launch-a-token-by) | 0% | -5.0% | -95.5% | 653,308 | Crypto, token launch, Pre-Market |
| [Will the Democratic Party candidate win the 2026 Texas Senate election by 12% or more?](https://polymarket.com/event/texas-senate-margin-of-victory-2026) | 98% | +0.3% | +94.9% | 274,808 | Midterms, Politics, Elections |
| [Will Ulf Kristersson be the next Prime Minister of Sweden?](https://polymarket.com/event/next-prime-minister-of-sweden) | 98% | +45.9% | +75.3% | 3,563,162 | Elections, World, World Elections |
| [Will Magdalena Andersson be the next Prime Minister of Sweden?](https://polymarket.com/event/next-prime-minister-of-sweden) | 1% | -45.2% | -70.2% | 4,432,290 | Elections, World, World Elections |
| [Netanyahu out by end of 2026?](https://polymarket.com/event/netanyahu-out-before-2027) | 82% | +39.0% | +61.0% | 3,711,698 | Geopolitics, World, Middle East |
| [Will Gadi Eizenkot be the next Prime Minister of Israel?](https://polymarket.com/event/who-will-be-the-next-prime-minister-of-israel-after-the-next-election) | 90% | +31.0% | +56.0% | 11,684,774 | Main Election, Israel Election, Politics |
| [Will Hyperliquid reach $100 by December 31, 2026?](https://polymarket.com/event/what-price-will-hyperliquid-hit-before-2027) | 8% | — | -65.5% | 888,204 | hyperliquid, Crypto, Yearly |
| [Will Benjamin Netanyahu be the next leader out before 2027?](https://polymarket.com/event/next-leader-out-of-power-before-2027-no-starmer-or-petro-20260630194619406) | 81% | +57.5% | +63.0% | 843,131 | Starmer, Politics, Geopolitics |
| [Will Bitcoin dip to $55,000 by December 31, 2026?](https://polymarket.com/event/what-price-will-bitcoin-hit-before-2027) | 60% | +6.0% | +49.0% | 9,971,952 | Bitcoin, Yearly, Hit Price |
| [Will AI solve the Riemann Hypothesis in 2026?](https://polymarket.com/event/which-math-problems-will-ai-solve-in-2026) | 64% | -5.5% | +56.0% | 901,470 | AI, Math, Tech |
| [Patriots vs. Chargers](https://polymarket.com/event/nfl-ne-lac-2026-11-30) | 94% | +56.5% | — | 794,954 | Sports, NFL, Games |
| [Israel x Iran ceasefire continues through November 30?](https://polymarket.com/event/israel-x-iran-ceasefire-continues-throughptptpt-20260716224448963) | 99% | +8.3% | +46.8% | 3,471,244 | Iran, Israel, Geopolitics |
| [Will Ethereum dip to $1,500 by December 31, 2026?](https://polymarket.com/event/what-price-will-ethereum-hit-before-2027) | 59% | +2.2% | +46.0% | 3,957,539 | Ethereum, Hit Price, Crypto Prices |
| [US x Iran Effective Ceasefire by November 22?](https://polymarket.com/event/us-x-iran-effective-ceasefire-begins-by-2-week-pause-20261108) | 86% | +51.0% | — | 886,874 | Iran, Politics, ceasefire |
| [Will it be confirmed that a software or configuration error caused the FAA's nationwide ground stop ](https://polymarket.com/event/what-technical-failure-caused-the-faas-nationwide-ground-stop) | 17% | -54.6% | — | 290,541 | FAA, Tech, hack |
| [US imports Russian diesel by December 31?](https://polymarket.com/event/us-imports-russian-diesel-by-october-31) | 8% | -1.0% | -54.5% | 277,359 | Oil, Trump, Russia |
| [Netanyahu out by June 30, 2027?](https://polymarket.com/event/netanyahu-out-before-2027) | 89% | +32.1% | +54.6% | 266,832 | Geopolitics, World, Middle East |
| [Israel x Iran ceasefire continues through December 15?](https://polymarket.com/event/israel-x-iran-ceasefire-continues-throughptptpt-20260716224448963) | 88% | +11.0% | +47.5% | 1,717,561 | Iran, Israel, Geopolitics |
| [US imports Russian diesel by November 30?](https://polymarket.com/event/us-imports-russian-diesel-by-october-31) | 2% | +0.1% | -50.6% | 691,030 | Oil, Trump, Russia |
| [Will there be at least 7500 measles cases in the U.S. in 2026?](https://polymarket.com/event/measles-cases-in-us-in-2026) | 73% | +19.0% | +52.5% | 360,106 | Rewards 20, 4.5, 50, Climate & Science, Weather |
