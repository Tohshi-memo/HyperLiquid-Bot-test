# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T12:22:27.345351+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10266`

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

- `market_context_high->unknown_24h` score `1019.5398` n `33` status `ready` deltaP `2.2569` edge `84.9466` maxDD `0.0`
- `market_context_high->unknown_4h` score `197.8218` n `57` status `ready` deltaP `4.3432` edge `16.4667` maxDD `-0.5073`
- `market_context_high->equity_24h` score `27.997` n `33` status `ready` deltaP `37.1528` edge `2.0854` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.9085` n `33` status `ready` deltaP `37.5947` edge `1.3321` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.6024` n `33` status `ready` deltaP `14.9306` edge `0.9473` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9673` n `33` status `ready` deltaP `22.1118` edge `0.1386` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.5864` n `57` status `ready` deltaP `11.0211` edge `0.2285` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.1846` n `33` status `ready` deltaP `27.3201` edge `0.0371` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `1.8415` n `57` status `ready` deltaP `6.7502` edge `0.4566` maxDD `-13.5743`
- `market_context_high->metal_24h` score `1.7106` n `33` status `ready` deltaP `11.5846` edge `0.1891` maxDD `-1.0949`
- `market_context_high->metal_4h` score `1.6882` n `57` status `ready` deltaP `16.2094` edge `0.0574` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.606` n `57` status `ready` deltaP `21.8549` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4411` n `57` status `ready` deltaP `12.6431` edge `0.0784` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.6434` n `57` status `ready` deltaP `4.344` edge `0.1214` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4704` n `57` status `ready` deltaP `14.5236` edge `0.0021` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0038` n `57` status `ready` deltaP `5.5836` edge `0.0014` maxDD `-0.1294`
- `market_context_high->unknown_1h` score `-0.2281` n `57` status `ready` deltaP `2.6474` edge `-0.0296` maxDD `-0.231`
- `market_context_high->index_4h` score `-0.4397` n `57` status `ready` deltaP `0.7221` edge `0.0089` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8294` n `57` status `ready` deltaP `-7.8947` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.1127` n `57` status `ready` deltaP `-2.8616` edge `0.0079` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
