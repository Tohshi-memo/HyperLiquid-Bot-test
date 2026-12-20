# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T17:13:28.800655+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9974`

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

- `market_context_high->commodity_24h` score `3.4253` n `33` status `ready` deltaP `34.0751` edge `0.1014` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.6168` n `33` status `ready` deltaP `21.007` edge `-0.0187` maxDD `-1.048`
- `market_context_high->commodity_1h` score `-0.2249` n `100` status `ready` deltaP `1.503` edge `0.0071` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.249` n `100` status `ready` deltaP `8.1037` edge `0.015` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6908` n `100` status `ready` deltaP `-1.6467` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8459` n `100` status `ready` deltaP `3.2744` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.8606` n `33` status `ready` deltaP `-15.1042` edge `0.0714` maxDD `-2.1499`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3469` n `100` status `ready` deltaP `-2.0` edge `-0.057` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3737` n `100` status `ready` deltaP `-10.1341` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_24h` score `-1.5328` n `33` status `ready` deltaP `-16.6825` edge `0.0075` maxDD `-0.7571`
- `market_context_high->index_1h` score `-1.6184` n `100` status `ready` deltaP `-11.6467` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.532` n `100` status `ready` deltaP `-2.8982` edge `-0.0611` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2466` n `100` status `ready` deltaP `-14.4431` edge `-0.0657` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3691` n `100` status `ready` deltaP `-16.3537` edge `-0.1182` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2047` n `100` status `ready` deltaP `-5.5244` edge `-0.1995` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.8261` n `100` status `ready` deltaP `1.8659` edge `-0.1561` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-5.9882` n `33` status `ready` deltaP `-25.0158` edge `-0.3796` maxDD `-11.0405`
- `market_context_high->crypto_major_24h` score `-5.9914` n `33` status `ready` deltaP `-12.5` edge `-0.4016` maxDD `-18.3226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
