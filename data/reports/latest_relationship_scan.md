# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T14:22:54.610678+00:00`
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

- `market_context_high->commodity_4h` score `-0.1985` n `103` status `ready` deltaP `10.3066` edge `0.0157` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2811` n `103` status `ready` deltaP `0.8575` edge `0.0042` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5505` n `103` status `ready` deltaP `0.9345` edge `-0.0015` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7398` n `103` status `ready` deltaP `-2.2048` edge `-0.0039` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8751` n `103` status `ready` deltaP `2.8046` edge `-0.0036` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0893` n `100` status `ready` deltaP `0.114` edge `-0.0004` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.1718` n `100` status `ready` deltaP `4.114` edge `-0.0778` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3171` n `103` status `ready` deltaP `-4.5613` edge `-0.0127` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5197` n `103` status `ready` deltaP `-1.6017` edge `-0.0543` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.5474` n `103` status `ready` deltaP `-10.7203` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5646` n `103` status `ready` deltaP `-13.2829` edge `-0.0083` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5505` n `103` status `ready` deltaP `-2.949` edge `-0.0623` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2182` n `103` status `ready` deltaP `-13.1199` edge `-0.0702` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.603` n `103` status `ready` deltaP `-18.2335` edge `-0.143` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8675` n `103` status `ready` deltaP `-4.73` edge `-0.1566` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1294` n `100` status `ready` deltaP `-18.4214` edge `-0.0692` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.3842` n `100` status `ready` deltaP `-5.8601` edge `-0.0398` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6052` n `103` status `ready` deltaP `1.2077` edge `-0.1333` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.0064` n `100` status `ready` deltaP `-30.1934` edge `-1.0129` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5371` n `100` status `ready` deltaP `-23.8411` edge `-1.3533` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
