# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T13:07:38.023868+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10456`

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

- `market_context_high->unknown_24h` score `886.3794` n `35` status `ready` deltaP `2.2569` edge `73.8499` maxDD `0.0`
- `market_context_high->unknown_4h` score `197.751` n `57` status `ready` deltaP `4.3432` edge `16.4608` maxDD `-0.5073`
- `market_context_high->equity_24h` score `26.5094` n `35` status `ready` deltaP `36.6319` edge `1.9649` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.5311` n `35` status `ready` deltaP `37.7679` edge `1.2995` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.4835` n `35` status `ready` deltaP `16.8353` edge `0.9247` maxDD `-16.7312`
- `market_context_high->index_24h` score `3.0048` n `35` status `ready` deltaP `23.1498` edge `0.1348` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8105` n `35` status `ready` deltaP `13.8343` edge `0.189` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.743` n `57` status `ready` deltaP `11.4784` edge `0.2385` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.2382` n `35` status `ready` deltaP `28.1846` edge `0.0358` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `1.9729` n `57` status `ready` deltaP `7.2075` edge `0.4704` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6918` n `57` status `ready` deltaP `16.2094` edge `0.0577` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6182` n `57` status `ready` deltaP `22.0074` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4867` n `57` status `ready` deltaP `12.7928` edge `0.0812` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.6707` n `57` status `ready` deltaP `4.1943` edge `0.1259` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.5111` n `57` status `ready` deltaP `14.9727` edge `0.0025` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0039` n `57` status `ready` deltaP `5.7333` edge `0.0014` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.4089` n `57` status `ready` deltaP `1.1794` edge `0.0098` maxDD `-0.2734`
- `market_context_high->unknown_1h` score `-0.7501` n `57` status `ready` deltaP `2.6474` edge `-0.0731` maxDD `-0.231`
- `market_context_high->metal_1h` score `-0.8372` n `57` status `ready` deltaP `-8.0444` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.0029` n `57` status `ready` deltaP `-2.4043` edge `0.014` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
