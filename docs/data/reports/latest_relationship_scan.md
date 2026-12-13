# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T09:22:25.434960+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9522`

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

- `market_context_high->unknown_24h` score `1030.005` n `33` status `ready` deltaP `2.2569` edge `85.8187` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.7355` n `52` status `ready` deltaP `4.1745` edge `15.6273` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2665` n `33` status `ready` deltaP `38.5417` edge `2.0986` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.1129` n `33` status `ready` deltaP `37.5947` edge `1.2658` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.5272` n `33` status `ready` deltaP `14.9306` edge `0.8577` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.6131` n `52` status `ready` deltaP `14.9273` edge `0.2523` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9589` n `33` status `ready` deltaP `22.1118` edge `0.1379` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.8176` n `52` status `ready` deltaP `10.319` edge `0.499` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.3717` n `33` status `ready` deltaP `29.4034` edge `0.0388` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.2088` n `52` status `ready` deltaP `21.5525` edge `0.061` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.1784` n `52` status `ready` deltaP `28.6351` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7703` n `33` status `ready` deltaP `12.6263` edge `0.1898` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `1.1042` n `57` status `ready` deltaP `10.9964` edge `0.0613` maxDD `-2.0741`
- `market_context_high->commodity_1h` score `0.4692` n `57` status `ready` deltaP `14.5236` edge `0.002` maxDD `-1.4446`
- `market_context_high->crypto_major_1h` score `0.4025` n `57` status `ready` deltaP `2.9967` edge `0.0995` maxDD `-2.4297`
- `market_context_high->fx_1h` score `0.0055` n `57` status `ready` deltaP `5.7333` edge `0.0016` maxDD `-0.1294`
- `market_context_high->unknown_1h` score `-0.1213` n `57` status `ready` deltaP `2.9468` edge `-0.0227` maxDD `-0.231`
- `market_context_high->metal_1h` score `-0.8535` n `57` status `ready` deltaP `-8.3438` edge `0.0011` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.9122` n `52` status `ready` deltaP `-1.8645` edge `0.0065` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.2718` n `52` status `ready` deltaP `-3.8462` edge `0.0012` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
