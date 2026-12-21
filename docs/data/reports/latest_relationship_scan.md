# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T15:52:47.309944+00:00`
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

- `market_context_high->commodity_4h` score `-0.2457` n `103` status `ready` deltaP `10.0018` edge `0.0138` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2764` n `103` status `ready` deltaP `0.8575` edge `0.0048` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5684` n `103` status `ready` deltaP `0.7848` edge `-0.0028` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7925` n `103` status `ready` deltaP `-2.8036` edge `-0.0043` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9312` n `103` status `ready` deltaP `1.89` edge `-0.0047` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0743` n `100` status `ready` deltaP `0.2867` edge `-0.0003` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.26` n `100` status `ready` deltaP `3.0777` edge `-0.0822` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3342` n `103` status `ready` deltaP `-4.5613` edge `-0.0149` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.4924` n `103` status `ready` deltaP `-1.3023` edge `-0.0528` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.4994` n `103` status `ready` deltaP `-10.2712` edge `-0.0056` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5638` n `103` status `ready` deltaP `-13.2829` edge `-0.0082` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5361` n `103` status `ready` deltaP `-2.7993` edge `-0.0621` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.0287` n `103` status `ready` deltaP `-12.6708` edge `-0.0574` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.5851` n `103` status `ready` deltaP `-18.2335` edge `-0.1407` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8995` n `103` status `ready` deltaP `-4.73` edge `-0.1607` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.2111` n `100` status `ready` deltaP `-19.1123` edge `-0.0714` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.2725` n `100` status `ready` deltaP `-4.8238` edge `-0.0374` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6496` n `103` status `ready` deltaP `1.2077` edge `-0.137` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.2069` n `100` status `ready` deltaP `-30.5389` edge `-1.0273` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5675` n `100` status `ready` deltaP `-23.8411` edge `-1.3572` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
