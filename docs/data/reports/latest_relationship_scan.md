# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T18:52:57.756473+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10189`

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

- `market_context_high->metal_24h` score `-0.3004` n `108` status `ready` deltaP `5.7871` edge `0.0307` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4111` n `125` status `ready` deltaP `1.5461` edge `-0.0018` maxDD `-0.421`
- `market_context_high->commodity_4h` score `-0.7687` n `118` status `ready` deltaP `4.6093` edge `-0.0133` maxDD `-1.6121`
- `market_context_high->metal_1h` score `-0.809` n `125` status `ready` deltaP `-2.4443` edge `-0.0058` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-0.8264` n `118` status `ready` deltaP `3.5422` edge `0.0016` maxDD `-0.8265`
- `market_context_high->index_4h` score `-1.5481` n `118` status `ready` deltaP `-12.2675` edge `-0.009` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.6949` n `125` status `ready` deltaP `-8.5497` edge `-0.0094` maxDD `-0.9877`
- `market_context_high->commodity_1h` score `-1.9943` n `125` status `ready` deltaP `-7.9042` edge `-0.0176` maxDD `-2.0054`
- `market_context_high->index_24h` score `-2.2654` n `108` status `ready` deltaP `-14.5834` edge `-0.0411` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3229` n `118` status `ready` deltaP `-5.5239` edge `-0.0228` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.1465` n `108` status `ready` deltaP `-2.2569` edge `-0.1107` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.8817` n `118` status `ready` deltaP `-17.3522` edge `-0.1239` maxDD `-12.646`
- `market_context_high->fx_24h` score `-3.9956` n `108` status `ready` deltaP `-3.125` edge `-0.0177` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0377` n `118` status `ready` deltaP `0.3591` edge `-0.2127` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.6378` n `125` status `ready` deltaP `-14.3928` edge `-0.0941` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.5214` n `125` status `ready` deltaP `-9.8455` edge `-0.1277` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.7079` n `125` status `ready` deltaP `-11.7449` edge `-0.1578` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.374` n `118` status `ready` deltaP `-4.5422` edge `-0.2328` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.3532` n `108` status `ready` deltaP `-15.3935` edge `-0.4371` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.293` n `108` status `ready` deltaP `-26.794` edge `-1.604` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
