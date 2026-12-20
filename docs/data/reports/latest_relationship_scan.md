# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T23:37:42.349720+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9420`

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

- `market_context_high->commodity_24h` score `1.4156` n `59` status `ready` deltaP `21.8784` edge `0.0194` maxDD `-1.45`
- `market_context_high->commodity_4h` score `-0.083` n `100` status `ready` deltaP `10.7717` edge `0.0185` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2857` n `103` status `ready` deltaP `0.5581` edge `0.0056` maxDD `-0.3427`
- `market_context_high->fx_24h` score `-0.3162` n `59` status `ready` deltaP `8.5274` edge `-0.0201` maxDD `-1.048`
- `market_context_high->metal_1h` score `-0.5855` n `103` status `ready` deltaP `0.186` edge `-0.001` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6655` n `103` status `ready` deltaP `-1.3066` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8613` n `100` status `ready` deltaP `3.0533` edge `-0.0035` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3775` n `100` status `ready` deltaP `-10.207` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5054` n `103` status `ready` deltaP `-10.2712` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.7075` n `103` status `ready` deltaP `-3.2484` edge `-0.0674` maxDD `-6.388`
- `market_context_high->metal_4h` score `-2.0722` n `100` status `ready` deltaP `-5.7504` edge `-0.0086` maxDD `-1.7265`
- `market_context_high->metal_24h` score `-2.2527` n `59` status `ready` deltaP `-15.9287` edge `0.0096` maxDD `-2.2908`
- `market_context_high->crypto_major_1h` score `-2.7567` n `103` status `ready` deltaP `-4.1466` edge `-0.0715` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.0092` n `59` status `ready` deltaP `-29.2828` edge `-0.0433` maxDD `-1.1157`
- `market_context_high->equity_1h` score `-3.2207` n `103` status `ready` deltaP `-13.787` edge `-0.0647` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.4733` n `100` status `ready` deltaP `-17.3379` edge `-0.125` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0931` n `100` status `ready` deltaP `-5.5982` edge `-0.1847` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9145` n `100` status `ready` deltaP `1.032` edge `-0.1579` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-8.8109` n `59` status `ready` deltaP `-7.2459` edge `-0.6673` maxDD `-28.4531`
- `market_context_high->equity_24h` score `-12.8969` n `59` status `ready` deltaP `-42.153` edge `-0.9317` maxDD `-19.9248`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
