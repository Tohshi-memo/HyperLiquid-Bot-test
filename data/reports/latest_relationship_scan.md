# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T00:07:34.278927+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8688`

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

- `market_context_high->fx_1h` score `-0.4141` n `115` status `ready` deltaP `1.7821` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4953` n `109` status `ready` deltaP `5.4441` edge `0.0219` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5917` n `115` status `ready` deltaP `-2.8013` edge `-0.0069` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-0.9551` n `115` status `ready` deltaP `6.6741` edge `0.0032` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.0206` n `115` status `ready` deltaP `4.6196` edge `-0.0149` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2836` n `115` status `ready` deltaP `-2.951` edge `-0.008` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4818` n `115` status `ready` deltaP `-9.4585` edge `-0.0089` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.7601` n `115` status `ready` deltaP `-1.6092` edge `-0.0102` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2325` n `115` status `ready` deltaP `-10.6655` edge `-0.0112` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5579` n `115` status `ready` deltaP `-7.4199` edge `-0.1118` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.0933` n `109` status `ready` deltaP `-4.1571` edge `-0.1302` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4784` n `115` status `ready` deltaP `-15.1207` edge `-0.1483` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6902` n `109` status `ready` deltaP `0.3631` edge `-0.0074` maxDD `-5.5361`
- `market_context_high->index_24h` score `-4.1729` n `109` status `ready` deltaP `-18.9348` edge `-0.0694` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-4.1829` n `115` status `ready` deltaP `-16.4085` edge `-0.0942` maxDD `-6.2655`
- `market_context_high->crypto_major_4h` score `-4.631` n `115` status `ready` deltaP `0.5143` edge `-0.2553` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-4.8951` n `115` status `ready` deltaP `-10.5064` edge `-0.1335` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.7393` n `115` status `ready` deltaP `-2.4788` edge `-0.2364` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.9902` n `109` status `ready` deltaP `-22.9517` edge `-0.8114` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.9571` n `109` status `ready` deltaP `-25.0303` edge `-1.4961` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
