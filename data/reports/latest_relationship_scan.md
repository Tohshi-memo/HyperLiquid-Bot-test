# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T18:22:38.318430+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8978`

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

- `market_context_high->commodity_1h` score `-0.2733` n `103` status `ready` deltaP `1.0072` edge `0.0042` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.3294` n `103` status `ready` deltaP `9.2396` edge `0.0119` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5965` n `103` status `ready` deltaP `0.4854` edge `-0.0044` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7673` n `103` status `ready` deltaP `-2.5042` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.8509` n `100` status `ready` deltaP `2.0138` edge `0.0068` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.9312` n `103` status `ready` deltaP `1.89` edge `-0.0047` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3459` n `103` status `ready` deltaP `-4.5613` edge `-0.0164` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.4216` n `100` status `ready` deltaP `1.3506` edge `-0.0914` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.5477` n `103` status `ready` deltaP `-1.6017` edge `-0.0579` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.5629` n `103` status `ready` deltaP `-10.87` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5685` n `103` status `ready` deltaP `-13.2829` edge `-0.0088` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.6332` n `103` status `ready` deltaP `-3.3981` edge `-0.0662` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2633` n `103` status `ready` deltaP `-13.569` edge `-0.0712` maxDD `-3.4892`
- `market_context_high->equity_4h` score `-3.6325` n `103` status `ready` deltaP `-18.2335` edge `-0.1473` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-3.9587` n `103` status `ready` deltaP `-4.73` edge `-0.1683` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.0671` n `100` status `ready` deltaP `-3.0967` edge `-0.0318` maxDD `-5.252`
- `market_context_high->index_24h` score `-4.2753` n `100` status `ready` deltaP `-19.285` edge `-0.0756` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.7842` n `103` status `ready` deltaP `1.0552` edge `-0.1472` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.5373` n `100` status `ready` deltaP `-31.5751` edge `-1.0495` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.6338` n `100` status `ready` deltaP `-23.8411` edge `-1.3657` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
