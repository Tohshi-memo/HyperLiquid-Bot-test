# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T16:07:34.966503+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8982`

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

- `market_context_high->commodity_4h` score `-0.2627` n `103` status `ready` deltaP `9.8493` edge `0.0134` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2779` n `103` status `ready` deltaP `0.8575` edge `0.0046` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5778` n `103` status `ready` deltaP `0.6351` edge `-0.003` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7913` n `103` status `ready` deltaP `-2.8036` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9399` n `103` status `ready` deltaP `1.7375` edge `-0.0048` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0557` n `100` status `ready` deltaP `0.4594` edge `0.0001` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.2753` n `100` status `ready` deltaP `2.905` edge `-0.083` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3366` n `103` status `ready` deltaP `-4.5613` edge `-0.0152` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.4924` n `103` status `ready` deltaP `-1.3023` edge `-0.0528` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.5126` n `103` status `ready` deltaP `-10.4209` edge `-0.0057` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5646` n `103` status `ready` deltaP `-13.2829` edge `-0.0083` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5529` n `103` status `ready` deltaP `-2.949` edge `-0.0625` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.057` n `103` status `ready` deltaP `-12.8205` edge `-0.059` maxDD `-3.4892`
- `market_context_high->equity_4h` score `-3.5857` n `103` status `ready` deltaP `-18.2335` edge `-0.1413` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-3.9096` n `103` status `ready` deltaP `-4.73` edge `-0.162` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.2321` n `100` status `ready` deltaP `-19.285` edge `-0.072` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.2527` n `100` status `ready` deltaP `-4.6511` edge `-0.0369` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6664` n `103` status `ready` deltaP `1.2077` edge `-0.1384` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.2084` n `100` status `ready` deltaP `-30.8843` edge `-1.0267` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.5909` n `100` status `ready` deltaP `-23.8411` edge `-1.3602` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
