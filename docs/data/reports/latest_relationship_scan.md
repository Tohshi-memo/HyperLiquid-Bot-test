# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T03:37:35.944748+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9178`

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

- `market_context_high->commodity_24h` score `0.1143` n `75` status `ready` deltaP `16.0622` edge `-0.0118` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0867` n `103` status `ready` deltaP `12.8208` edge `0.0227` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2577` n `103` status `ready` deltaP `1.0072` edge `0.0062` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5964` n `103` status `ready` deltaP `0.186` edge `-0.0024` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.705` n `103` status `ready` deltaP `-1.7557` edge `-0.004` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.878` n `103` status `ready` deltaP `2.7338` edge `-0.0035` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.2824` n `75` status `ready` deltaP `-4.5043` edge `0.0143` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3811` n `103` status `ready` deltaP `-5.8519` edge `-0.0123` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4385` n `103` status `ready` deltaP `-11.0682` edge `-0.0069` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5102` n `103` status `ready` deltaP `-10.2712` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6459` n `103` status `ready` deltaP `-2.7993` edge `-0.0625` maxDD `-6.388`
- `market_context_high->fx_24h` score `-2.2581` n `75` status `ready` deltaP `-2.2867` edge `-0.0299` maxDD `-2.1088`
- `market_context_high->crypto_major_1h` score `-2.6788` n `103` status `ready` deltaP `-3.5478` edge `-0.069` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.1759` n `75` status `ready` deltaP `-29.1675` edge `-0.0606` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-3.3095` n `103` status `ready` deltaP `-14.0864` edge `-0.0701` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.5624` n `103` status `ready` deltaP `-17.387` edge `-0.1361` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0191` n `103` status `ready` deltaP `-5.1115` edge `-0.1735` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-6.0135` n `103` status `ready` deltaP `-0.2364` edge `-0.1577` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-14.1424` n `75` status `ready` deltaP `-15.8411` edge `-0.9732` maxDD `-49.4124`
- `market_context_high->equity_24h` score `-15.0068` n `75` status `ready` deltaP `-42.1001` edge `-1.0865` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
