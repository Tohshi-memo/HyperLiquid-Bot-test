# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T05:52:35.236513+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9244`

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

- `market_context_high->commodity_24h` score `0.149` n `84` status `ready` deltaP `17.0614` edge `-0.0207` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0139` n `103` status `ready` deltaP `12.1359` edge `0.0212` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2289` n `103` status `ready` deltaP `1.4563` edge `0.0069` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6391` n `103` status `ready` deltaP `-1.0072` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6416` n `103` status `ready` deltaP `-0.5625` edge `-0.0032` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.8332` n `103` status `ready` deltaP `3.4144` edge `-0.0023` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.961` n `84` status `ready` deltaP `-0.4873` edge `0.0143` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3822` n `103` status `ready` deltaP `-5.9333` edge `-0.0119` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4585` n `103` status `ready` deltaP `-11.3012` edge `-0.0079` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5869` n `103` status `ready` deltaP `-11.1694` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6404` n `103` status `ready` deltaP `-2.7993` edge `-0.0618` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7075` n `103` status `ready` deltaP `-3.8472` edge `-0.0694` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-3.1938` n `84` status `ready` deltaP `-5.4466` edge `-0.0364` maxDD `-3.1417`
- `market_context_high->equity_1h` score `-3.4677` n `103` status `ready` deltaP `-15.284` edge `-0.0753` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.6542` n `103` status `ready` deltaP `-17.4713` edge `-0.1473` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0397` n `103` status `ready` deltaP `-5.4922` edge `-0.1736` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4051` n `84` status `ready` deltaP `-23.0076` edge `-0.0616` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.858` n `103` status `ready` deltaP `0.5979` edge `-0.1503` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.4564` n `84` status `ready` deltaP `-35.3688` edge `-1.0608` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-16.4162` n `84` status `ready` deltaP `-19.2697` edge `-1.0876` maxDD `-58.7527`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
