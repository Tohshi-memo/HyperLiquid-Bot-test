# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T05:07:34.126481+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8418`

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

- `market_context_high->metal_24h` score `0.0433` n `103` status `ready` deltaP `7.4619` edge `0.045` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2253` n `109` status `ready` deltaP `10.2568` edge `0.0138` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.408` n `109` status `ready` deltaP `-1.2072` edge `0.0022` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4521` n `109` status `ready` deltaP `1.2264` edge `-0.0028` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.54` n `109` status `ready` deltaP `1.0767` edge `-0.0011` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8822` n `109` status `ready` deltaP `-8.3585` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0348` n `109` status `ready` deltaP `-0.3035` edge `-0.0049` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4811` n `109` status `ready` deltaP `-11.6008` edge `-0.0088` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8628` n `109` status `ready` deltaP `-4.1284` edge `-0.0764` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8872` n `103` status `ready` deltaP `-3.1031` edge `-0.1214` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.4106` n `109` status `ready` deltaP `-14.8533` edge `-0.0725` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.5378` n `109` status `ready` deltaP `-7.0112` edge `-0.0947` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5877` n `103` status `ready` deltaP `2.0041` edge `-0.0098` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.637` n `109` status `ready` deltaP `-17.255` edge `-0.1544` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.3701` n `109` status `ready` deltaP `-4.8851` edge `-0.22` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6314` n `103` status `ready` deltaP `-21.3508` edge `-0.0915` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.805` n `109` status `ready` deltaP `-1.0545` edge `-0.2182` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.1703` n `103` status `ready` deltaP `-23.574` edge `-1.3277` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.3594` n `103` status `ready` deltaP `-33.0468` edge `-1.1082` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
