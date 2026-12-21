# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T15:37:40.619737+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8970`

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

- `market_context_high->commodity_4h` score `-0.2433` n `103` status `ready` deltaP `10.0018` edge `0.014` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2772` n `103` status `ready` deltaP `0.8575` edge `0.0047` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5661` n `103` status `ready` deltaP `0.7848` edge `-0.0025` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7925` n `103` status `ready` deltaP `-2.8036` edge `-0.0043` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9225` n `103` status `ready` deltaP `2.0424` edge `-0.0046` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0941` n `100` status `ready` deltaP `0.114` edge `-0.0008` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.2464` n `100` status `ready` deltaP `3.2504` edge `-0.0816` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3319` n `103` status `ready` deltaP `-4.5613` edge `-0.0146` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.4863` n `103` status `ready` deltaP `-10.1215` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.4932` n `103` status `ready` deltaP `-1.3023` edge `-0.0529` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5631` n `103` status `ready` deltaP `-13.2829` edge `-0.0081` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5145` n `103` status `ready` deltaP `-2.6496` edge `-0.0613` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-2.9999` n `103` status `ready` deltaP `-12.5211` edge `-0.056` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.5765` n `103` status `ready` deltaP `-18.2335` edge `-0.1396` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8948` n `103` status `ready` deltaP `-4.73` edge `-0.1601` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1901` n `100` status `ready` deltaP `-18.9396` edge `-0.0708` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.2923` n `100` status `ready` deltaP `-4.9965` edge `-0.0379` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.646` n `103` status `ready` deltaP `1.2077` edge `-0.1367` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.1529` n `100` status `ready` deltaP `-30.5389` edge `-1.0228` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5636` n `100` status `ready` deltaP `-23.8411` edge `-1.3567` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
