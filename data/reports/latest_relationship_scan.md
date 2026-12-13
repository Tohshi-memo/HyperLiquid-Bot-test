# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T15:37:36.212296+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10428`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_24h` score `710.4059` n `45` status `ready` deltaP `2.0833` edge `59.1866` maxDD `0.0`
- `market_context_high->unknown_4h` score `209.3996` n `57` status `ready` deltaP `4.4956` edge `17.4305` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `33.4259` n `57` status `ready` deltaP `2.9468` edge `2.7729` maxDD `-0.231`
- `market_context_high->equity_24h` score `20.7017` n `45` status `ready` deltaP `34.8958` edge `1.4925` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.6461` n `45` status `ready` deltaP `38.0556` edge `1.1405` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.4044` n `45` status `ready` deltaP `22.9514` edge `0.794` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.4171` n `45` status `ready` deltaP `22.2569` edge `0.1834` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0598` n `45` status `ready` deltaP `26.493` edge `0.1171` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8943` n `57` status `ready` deltaP `12.5454` edge `0.244` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0968` n `57` status `ready` deltaP `7.9697` edge `0.4812` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7038` n `57` status `ready` deltaP `16.2094` edge `0.0587` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6194` n `57` status `ready` deltaP `22.0074` edge `0.0194` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5167` n `57` status `ready` deltaP `12.7928` edge `0.0837` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4699` n `45` status `ready` deltaP `29.4792` edge `0.0291` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6536` n `57` status `ready` deltaP `3.8949` edge `0.1257` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4584` n `57` status `ready` deltaP `14.3739` edge `0.0021` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0038` n `57` status `ready` deltaP `5.5836` edge `0.0014` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3401` n `57` status `ready` deltaP `2.2464` edge `0.0115` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8029` n `57` status `ready` deltaP `-7.4456` edge `0.0016` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.8099` n `57` status `ready` deltaP `-1.6421` edge `0.025` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
