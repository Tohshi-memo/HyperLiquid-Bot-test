# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T13:22:26.488235+00:00`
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

- `market_context_high->unknown_24h` score `827.8134` n `36` status `ready` deltaP `2.2569` edge `68.9694` maxDD `0.0`
- `market_context_high->unknown_4h` score `197.3466` n `57` status `ready` deltaP `4.3432` edge `16.4271` maxDD `-0.5073`
- `market_context_high->equity_24h` score `25.8283` n `36` status `ready` deltaP `36.4583` edge `1.9093` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.298` n `36` status `ready` deltaP `37.6736` edge `1.2807` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.3343` n `36` status `ready` deltaP `17.5347` edge `0.9076` maxDD `-16.7312`
- `market_context_high->index_24h` score `3.0213` n `36` status `ready` deltaP `23.6111` edge `0.1331` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8958` n `36` status `ready` deltaP `14.9306` edge `0.1888` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7647` n `57` status `ready` deltaP `11.6308` edge `0.2393` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.0535` n `36` status `ready` deltaP `26.0417` edge `0.0347` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `1.991` n `57` status `ready` deltaP `7.3599` edge `0.4717` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.693` n `57` status `ready` deltaP `16.2094` edge `0.0578` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6304` n `57` status `ready` deltaP `22.1598` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4579` n `57` status `ready` deltaP `12.6431` edge `0.0798` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.6434` n `57` status `ready` deltaP `4.0446` edge `0.1234` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.5111` n `57` status `ready` deltaP `14.9727` edge `0.0025` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0125` n `57` status `ready` deltaP `5.883` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3994` n `57` status `ready` deltaP `1.3318` edge `0.01` maxDD `-0.2734`
- `market_context_high->unknown_1h` score `-0.7465` n `57` status `ready` deltaP `2.6474` edge `-0.0728` maxDD `-0.231`
- `market_context_high->metal_1h` score `-0.8372` n `57` status `ready` deltaP `-8.0444` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.9703` n `57` status `ready` deltaP `-2.2519` edge `0.0157` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
