# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T20:22:31.961386+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8690`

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

- `market_context_high->fx_1h` score `-0.426` n `115` status `ready` deltaP `1.6324` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4449` n `109` status `ready` deltaP `5.4441` edge `0.0261` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6353` n `115` status `ready` deltaP `-3.5498` edge `-0.0075` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.1009` n `114` status `ready` deltaP `5.2258` edge `0.0007` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.1079` n `114` status `ready` deltaP `3.934` edge `-0.0176` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1123` n `115` status `ready` deltaP `-1.1546` edge `-0.0057` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.3297` n `115` status `ready` deltaP `-7.8118` edge `-0.0072` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.5244` n `114` status `ready` deltaP `0.2273` edge `-0.0028` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.0778` n `114` status `ready` deltaP `-9.3015` edge `-0.0074` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2834` n `115` status `ready` deltaP `-6.0726` edge `-0.0856` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.1141` n `114` status `ready` deltaP `-13.6499` edge `-0.1114` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.1509` n `109` status `ready` deltaP `-4.1571` edge `-0.135` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.4518` n `109` status `ready` deltaP `2.9673` edge `-0.0049` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-3.5429` n `114` status `ready` deltaP `2.4043` edge `-0.1284` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-3.912` n `115` status `ready` deltaP `-14.7618` edge `-0.0826` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.305` n `115` status `ready` deltaP `-8.8597` edge `-0.0953` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.5373` n `109` status `ready` deltaP `-21.539` edge `-0.0824` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-5.706` n `114` status `ready` deltaP `-1.4121` edge `-0.1574` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.7369` n `109` status `ready` deltaP `-25.5559` edge `-0.9396` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.3709` n `109` status `ready` deltaP `-22.4261` edge `-1.3101` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
