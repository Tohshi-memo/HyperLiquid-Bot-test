# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T09:07:29.421361+00:00`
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

- `market_context_high->unknown_24h` score `1032.297` n `33` status `ready` deltaP `2.2569` edge `86.0097` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.5699` n `52` status `ready` deltaP `4.1745` edge `15.6135` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2785` n `33` status `ready` deltaP `38.5417` edge `2.0996` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.0217` n `33` status `ready` deltaP `37.5947` edge `1.2582` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.4192` n `33` status `ready` deltaP `14.9306` edge `0.8487` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.5313` n `52` status `ready` deltaP `14.7748` edge `0.2465` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9589` n `33` status `ready` deltaP `22.1118` edge `0.1379` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.7582` n `52` status `ready` deltaP `10.1665` edge `0.4924` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.3879` n `33` status `ready` deltaP `29.577` edge `0.039` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1966` n `52` status `ready` deltaP `21.4001` edge `0.061` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.1784` n `52` status `ready` deltaP `28.6351` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7695` n `33` status `ready` deltaP `12.6263` edge `0.1897` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `1.085` n `57` status `ready` deltaP `10.8467` edge `0.0607` maxDD `-2.0741`
- `market_context_high->commodity_1h` score `0.4572` n `57` status `ready` deltaP `14.3739` edge `0.002` maxDD `-1.4446`
- `market_context_high->crypto_major_1h` score `0.3877` n `57` status `ready` deltaP `2.847` edge `0.0986` maxDD `-2.4297`
- `market_context_high->fx_1h` score `0.0055` n `57` status `ready` deltaP `5.7333` edge `0.0016` maxDD `-0.1294`
- `market_context_high->unknown_1h` score `-0.1225` n `57` status `ready` deltaP `2.9468` edge `-0.0228` maxDD `-0.231`
- `market_context_high->metal_1h` score `-0.8535` n `57` status `ready` deltaP `-8.3438` edge `0.0011` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.9134` n `52` status `ready` deltaP `-1.8645` edge `0.0064` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.2826` n `52` status `ready` deltaP `-3.8462` edge `0.0003` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
