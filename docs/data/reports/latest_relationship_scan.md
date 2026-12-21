# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T14:52:41.520219+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8962`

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

- `market_context_high->commodity_4h` score `-0.2069` n `103` status `ready` deltaP `10.3066` edge `0.015` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2787` n `103` status `ready` deltaP `0.8575` edge `0.0045` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5637` n `103` status `ready` deltaP `0.7848` edge `-0.0022` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7661` n `103` status `ready` deltaP `-2.5042` edge `-0.0041` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.894` n `103` status `ready` deltaP `2.4997` edge `-0.004` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0965` n `100` status `ready` deltaP `0.114` edge `-0.001` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.1999` n `100` status `ready` deltaP `3.7686` edge `-0.0791` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3264` n `103` status `ready` deltaP `-4.5613` edge `-0.0139` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5197` n `103` status `ready` deltaP `-1.6017` edge `-0.0543` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.5306` n `103` status `ready` deltaP `-10.5706` edge `-0.0062` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5646` n `103` status `ready` deltaP `-13.2829` edge `-0.0083` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5529` n `103` status `ready` deltaP `-2.949` edge `-0.0625` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.1222` n `103` status `ready` deltaP `-12.8205` edge `-0.0642` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.5937` n `103` status `ready` deltaP `-18.2335` edge `-0.1418` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8792` n `103` status `ready` deltaP `-4.73` edge `-0.1581` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1655` n `100` status `ready` deltaP `-18.7668` edge `-0.0699` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.347` n `100` status `ready` deltaP `-5.5147` edge `-0.039` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6148` n `103` status `ready` deltaP `1.2077` edge `-0.1341` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.0881` n `100` status `ready` deltaP `-30.5389` edge `-1.0174` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5402` n `100` status `ready` deltaP `-23.8411` edge `-1.3537` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
