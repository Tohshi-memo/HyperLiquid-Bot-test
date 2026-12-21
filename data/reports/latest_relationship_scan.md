# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T13:37:32.627613+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8950`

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

- `market_context_high->commodity_4h` score `-0.1355` n `103` status `ready` deltaP `10.7639` edge `0.0179` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2585` n `103` status `ready` deltaP `1.1569` edge `0.0051` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5785` n `103` status `ready` deltaP `0.4854` edge `-0.0021` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7146` n `103` status `ready` deltaP `-1.9054` edge `-0.0038` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8466` n `103` status `ready` deltaP `3.2619` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0953` n `100` status `ready` deltaP `0.114` edge `-0.0009` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.1262` n `100` status `ready` deltaP `4.6321` edge `-0.0754` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3069` n `103` status `ready` deltaP `-4.5613` edge `-0.0114` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5508` n `103` status `ready` deltaP `-1.9011` edge `-0.0563` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5662` n `103` status `ready` deltaP `-13.2829` edge `-0.0085` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5881` n `103` status `ready` deltaP `-11.1694` edge `-0.007` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.5984` n `103` status `ready` deltaP `-3.2484` edge `-0.0643` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2481` n `103` status `ready` deltaP `-13.4193` edge `-0.0707` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.6116` n `103` status `ready` deltaP `-18.2335` edge `-0.1441` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8605` n `103` status `ready` deltaP `-4.73` edge `-0.1557` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.0922` n `100` status `ready` deltaP `-18.076` edge `-0.0684` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.4377` n `100` status `ready` deltaP `-6.3782` edge `-0.0408` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.604` n `103` status `ready` deltaP `1.2077` edge `-0.1332` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.8882` n `100` status `ready` deltaP `-29.6753` edge `-1.0065` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5917` n `100` status `ready` deltaP `-23.8411` edge `-1.3603` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
