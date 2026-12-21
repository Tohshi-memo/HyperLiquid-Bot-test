# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T04:37:47.363768+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9154`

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

- `market_context_high->commodity_24h` score `0.1365` n `79` status `ready` deltaP `17.0591` edge `-0.0156` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0551` n `103` status `ready` deltaP `12.5164` edge `0.0221` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2483` n `103` status `ready` deltaP `1.1569` edge `0.0064` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6322` n `103` status `ready` deltaP `-0.4128` edge `-0.003` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6535` n `103` status `ready` deltaP `-1.1569` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8408` n `103` status `ready` deltaP `3.3427` edge `-0.0028` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.1438` n `79` status `ready` deltaP `-2.5623` edge `0.0129` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3741` n `103` status `ready` deltaP `-5.8519` edge `-0.0114` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.448` n `103` status `ready` deltaP `-11.2204` edge `-0.0071` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5222` n `103` status `ready` deltaP `-10.4209` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6654` n `103` status `ready` deltaP `-3.0987` edge `-0.063` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.6788` n `103` status `ready` deltaP `-3.5478` edge `-0.069` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-2.6788` n `79` status `ready` deltaP `-3.8237` edge `-0.0327` maxDD `-2.5365`
- `market_context_high->index_24h` score `-3.0308` n `79` status `ready` deltaP `-26.2128` edge `-0.0617` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-3.3634` n `103` status `ready` deltaP `-14.5355` edge `-0.0716` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.5969` n `103` status `ready` deltaP `-17.5392` edge `-0.1395` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.9807` n `103` status `ready` deltaP `-4.8071` edge `-0.1706` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-5.893` n `103` status `ready` deltaP `0.2202` edge `-0.1507` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.7939` n `79` status `ready` deltaP `-38.8754` edge `-1.0807` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-15.2505` n `79` status `ready` deltaP `-17.4614` edge `-1.0296` maxDD `-54.068`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
