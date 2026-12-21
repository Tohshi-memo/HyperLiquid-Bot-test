# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T18:37:34.526594+00:00`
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

- `market_context_high->commodity_1h` score `-0.2725` n `103` status `ready` deltaP `1.0072` edge `0.0043` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.3428` n `103` status `ready` deltaP `9.0871` edge `0.0118` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5871` n `103` status `ready` deltaP `0.6351` edge `-0.0042` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7553` n `103` status `ready` deltaP `-2.3545` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.8239` n `100` status `ready` deltaP `2.1865` edge `0.0079` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.9225` n `103` status `ready` deltaP `2.0424` edge `-0.0046` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3459` n `103` status `ready` deltaP `-4.5613` edge `-0.0164` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.4407` n `100` status `ready` deltaP `1.1779` edge `-0.0927` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.5594` n `103` status `ready` deltaP `-1.7514` edge `-0.0584` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5598` n `103` status `ready` deltaP `-13.1304` edge `-0.0087` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5617` n `103` status `ready` deltaP `-10.87` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6308` n `103` status `ready` deltaP `-3.3981` edge `-0.066` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2525` n `103` status `ready` deltaP `-13.569` edge `-0.0703` maxDD `-3.4892`
- `market_context_high->equity_4h` score `-3.6325` n `103` status `ready` deltaP `-18.2335` edge `-0.1473` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-3.9642` n `103` status `ready` deltaP `-4.73` edge `-0.169` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.0461` n `100` status `ready` deltaP `-2.924` edge `-0.0312` maxDD `-5.252`
- `market_context_high->index_24h` score `-4.2789` n `100` status `ready` deltaP `-19.285` edge `-0.0759` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.7962` n `103` status `ready` deltaP `1.0552` edge `-0.1482` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.5631` n `100` status `ready` deltaP `-31.7478` edge `-1.0505` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.6315` n `100` status `ready` deltaP `-23.8411` edge `-1.3654` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
