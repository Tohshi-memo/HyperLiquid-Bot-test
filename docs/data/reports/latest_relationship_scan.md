# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T05:22:30.934250+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9108`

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

- `market_context_high->commodity_24h` score `0.2336` n `82` status `ready` deltaP `17.6987` edge `-0.0179` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0285` n `103` status `ready` deltaP `12.2883` edge `0.0214` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2476` n `103` status `ready` deltaP `1.1569` edge `0.0065` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.626` n `103` status `ready` deltaP `-0.8575` edge `-0.0034` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6517` n `103` status `ready` deltaP `-0.7122` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.8435` n `103` status `ready` deltaP `3.2619` edge `-0.0026` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0144` n `82` status `ready` deltaP `-1.2743` edge `0.0151` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3814` n `103` status `ready` deltaP `-5.9333` edge `-0.0118` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4553` n `103` status `ready` deltaP `-11.3012` edge `-0.0075` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5617` n `103` status `ready` deltaP `-10.87` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6529` n `103` status `ready` deltaP `-2.949` edge `-0.0624` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.6944` n `103` status `ready` deltaP `-3.6975` edge `-0.0693` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-2.9946` n `82` status `ready` deltaP `-4.8338` edge `-0.0351` maxDD `-2.9111`
- `market_context_high->equity_1h` score `-3.4269` n `103` status `ready` deltaP `-14.9846` edge `-0.0739` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.623` n `103` status `ready` deltaP `-17.4713` edge `-0.1433` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0083` n `103` status `ready` deltaP `-5.1874` edge `-0.1716` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5017` n `82` status `ready` deltaP `-24.2302` edge `-0.0615` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8508` n `103` status `ready` deltaP `0.5979` edge `-0.1497` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.5837` n `82` status `ready` deltaP `-36.7075` edge `-1.0682` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-15.9822` n `82` status `ready` deltaP `-18.5728` edge `-1.0663` maxDD `-57.0435`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
