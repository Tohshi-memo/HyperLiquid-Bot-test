# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T09:37:30.650000+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8926`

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

- `market_context_high->commodity_4h` score `0.1046` n `103` status `ready` deltaP `12.7457` edge `0.0247` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1993` n `103` status `ready` deltaP `1.9054` edge `0.0077` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6198` n `103` status `ready` deltaP `-0.1134` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7256` n `103` status `ready` deltaP `5.2436` edge `-0.0007` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-0.8443` n `99` status `ready` deltaP `6.5997` edge `-0.0592` maxDD `-2.1102`
- `market_context_high->metal_24h` score `-1.2412` n `99` status `ready` deltaP `-1.5596` edge `-0.0019` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3906` n `103` status `ready` deltaP `-5.7809` edge `-0.014` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5518` n `103` status `ready` deltaP `-12.8256` edge `-0.0097` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5869` n `103` status `ready` deltaP `-11.1694` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6116` n `103` status `ready` deltaP `-2.4999` edge `-0.0601` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7111` n `103` status `ready` deltaP `-4.1466` edge `-0.0677` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.482` n `103` status `ready` deltaP `-15.5834` edge `-0.0745` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.826` n `99` status `ready` deltaP `-15.8581` edge `-0.061` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.8692` n `103` status `ready` deltaP `-18.9957` edge `-0.1647` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1189` n `103` status `ready` deltaP `-5.9496` edge `-0.1807` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.6128` n `99` status `ready` deltaP `-8.8083` edge `-0.0449` maxDD `-5.1292`
- `market_context_high->crypto_major_4h` score `-6.1161` n `103` status `ready` deltaP `-0.4691` edge `-0.1647` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.8825` n `99` status `ready` deltaP `-27.4978` edge `-1.0001` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-21.0891` n `99` status `ready` deltaP `-23.5987` edge `-1.3278` maxDD `-80.1549`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
