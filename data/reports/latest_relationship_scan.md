# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T14:52:37.701015+00:00`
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

- `market_context_high->unknown_24h` score `607.9595` n `42` status `ready` deltaP `2.0833` edge `50.6494` maxDD `0.0`
- `market_context_high->unknown_4h` score `214.334` n `57` status `ready` deltaP `4.4956` edge `17.8417` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `25.5359` n `57` status `ready` deltaP `2.6474` edge `2.1174` maxDD `-0.231`
- `market_context_high->equity_24h` score `22.2601` n `42` status `ready` deltaP `35.4167` edge `1.6189` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `17.2761` n `42` status `ready` deltaP `38.0704` edge `1.1929` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.6837` n `42` status `ready` deltaP `21.5526` edge `0.8266` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.2808` n `42` status `ready` deltaP `20.2381` edge `0.1855` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0623` n `42` status `ready` deltaP `25.7441` edge `0.1223` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8749` n `57` status `ready` deltaP `12.393` edge `0.2434` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.089` n `57` status `ready` deltaP `7.9697` edge `0.4802` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7014` n `57` status `ready` deltaP `16.2094` edge `0.0585` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6182` n `57` status `ready` deltaP `22.0074` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4532` n `57` status `ready` deltaP `12.4934` edge `0.0804` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4359` n `42` status `ready` deltaP `28.5714` edge `0.0308` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6302` n `57` status `ready` deltaP `3.8949` edge `0.1227` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4716` n `57` status `ready` deltaP `14.5236` edge `0.0022` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0038` n `57` status `ready` deltaP `5.5836` edge `0.0014` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3504` n `57` status `ready` deltaP `2.094` edge `0.0112` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8037` n `57` status `ready` deltaP `-7.4456` edge `0.0015` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.8219` n `57` status `ready` deltaP `-1.6421` edge `0.024` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
