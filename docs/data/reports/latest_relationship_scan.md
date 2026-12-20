# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T16:37:30.878400+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10262`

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

- `market_context_high->commodity_24h` score `3.4721` n `31` status `ready` deltaP `33.2494` edge `0.1108` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.6747` n `31` status `ready` deltaP `22.2558` edge `-0.0196` maxDD `-1.048`
- `market_context_high->commodity_1h` score `-0.2171` n `100` status `ready` deltaP `1.6527` edge `0.0071` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.249` n `100` status `ready` deltaP `8.1037` edge `0.015` maxDD `-0.4094`
- `market_context_high->metal_24h` score `-0.6175` n `31` status `ready` deltaP `-12.9536` edge `0.0795` maxDD `-2.1178`
- `market_context_high->fx_1h` score `-0.7028` n `100` status `ready` deltaP `-1.7964` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8467` n `100` status `ready` deltaP `3.2744` edge `-0.0031` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->index_24h` score `-1.2661` n `31` status `ready` deltaP `-14.1409` edge `0.0156` maxDD `-0.6916`
- `market_context_high->crypto_alt_1h` score `-1.3469` n `100` status `ready` deltaP `-2.0` edge `-0.057` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3824` n `100` status `ready` deltaP `-10.2866` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6065` n `100` status `ready` deltaP `-11.497` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5308` n `100` status `ready` deltaP `-2.8982` edge `-0.061` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2478` n `100` status `ready` deltaP `-14.4431` edge `-0.0658` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3714` n `100` status `ready` deltaP `-16.3537` edge `-0.1185` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.233` n `100` status `ready` deltaP `-5.8293` edge `-0.2011` maxDD `-18.2189`
- `market_context_high->equity_24h` score `-5.0169` n `31` status `ready` deltaP `-22.4742` edge `-0.2934` maxDD `-9.9976`
- `market_context_high->crypto_major_24h` score `-5.3225` n `31` status `ready` deltaP `-10.3494` edge `-0.3544` maxDD `-17.0515`
- `market_context_high->crypto_major_4h` score `-5.8817` n `100` status `ready` deltaP `1.561` edge `-0.1587` maxDD `-20.6814`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
