# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T18:52:37.318030+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9089`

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

- `market_context_high->commodity_1h` score `-0.2942` n `104` status `ready` deltaP `0.6621` edge `0.0041` maxDD `-0.3648`
- `market_context_high->commodity_4h` score `-0.344` n `103` status `ready` deltaP `9.0871` edge `0.0117` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5616` n `104` status `ready` deltaP `1.1112` edge `-0.0041` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7145` n `104` status `ready` deltaP `-1.8597` edge `-0.0041` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.81` n `100` status `ready` deltaP `2.2699` edge `0.0085` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.9138` n `103` status `ready` deltaP `2.1948` edge `-0.0045` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3467` n `103` status `ready` deltaP `-4.5613` edge `-0.0165` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.4536` n `100` status `ready` deltaP `1.0796` edge `-0.0937` maxDD `-2.3222`
- `market_context_high->index_1h` score `-1.5126` n `104` status `ready` deltaP `-10.3005` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.5311` n `104` status `ready` deltaP `-1.3876` edge `-0.0572` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5685` n `103` status `ready` deltaP `-13.2829` edge `-0.0088` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.6701` n `104` status `ready` deltaP `-3.6965` edge `-0.0669` maxDD `-7.144`
- `market_context_high->equity_1h` score `-3.2614` n `104` status `ready` deltaP `-13.83` edge `-0.0693` maxDD `-3.4892`
- `market_context_high->equity_4h` score `-3.6482` n `103` status `ready` deltaP `-18.3859` edge `-0.1483` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-3.9728` n `103` status `ready` deltaP `-4.73` edge `-0.1701` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.0312` n `100` status `ready` deltaP `-2.8131` edge `-0.0307` maxDD `-5.252`
- `market_context_high->index_24h` score `-4.2952` n `100` status `ready` deltaP `-19.3979` edge `-0.0765` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8058` n `103` status `ready` deltaP `1.0552` edge `-0.149` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.6129` n `100` status `ready` deltaP `-31.8754` edge `-1.0538` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.6802` n `100` status `ready` deltaP `-23.9239` edge `-1.3711` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
