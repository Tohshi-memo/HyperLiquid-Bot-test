# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T06:37:46.410069+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9214`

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

- `market_context_high->commodity_4h` score `0.0163` n `103` status `ready` deltaP `12.1359` edge `0.0214` maxDD `-0.4094`
- `market_context_high->commodity_24h` score `-0.1087` n `87` status `ready` deltaP `14.6805` edge `-0.0263` maxDD `-1.45`
- `market_context_high->commodity_1h` score `-0.1993` n `103` status `ready` deltaP `1.9054` edge `0.0077` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.64` n `103` status `ready` deltaP `-0.5625` edge `-0.003` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6631` n `103` status `ready` deltaP `-1.3066` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8063` n `103` status `ready` deltaP `3.8717` edge `-0.0019` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.8936` n `87` status `ready` deltaP `0.5955` edge `0.0127` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3892` n `103` status `ready` deltaP `-5.9333` edge `-0.0128` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4695` n `103` status `ready` deltaP `-11.4536` edge `-0.0083` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5881` n `103` status `ready` deltaP `-11.1694` edge `-0.007` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6311` n `103` status `ready` deltaP `-2.6496` edge `-0.0616` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7015` n `103` status `ready` deltaP `-3.8472` edge `-0.0689` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.476` n `103` status `ready` deltaP `-15.4337` edge `-0.075` maxDD `-3.609`
- `market_context_high->fx_24h` score `-3.4769` n `87` status `ready` deltaP `-6.2832` edge `-0.0378` maxDD `-3.4712`
- `market_context_high->equity_4h` score `-3.6807` n `103` status `ready` deltaP `-17.4713` edge `-0.1507` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0829` n `103` status `ready` deltaP `-5.7971` edge `-0.1771` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.2657` n `87` status `ready` deltaP `-21.3091` edge `-0.0613` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8966` n `103` status `ready` deltaP `0.4455` edge `-0.1525` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-17.1604` n `87` status `ready` deltaP `-20.2549` edge `-1.1246` maxDD `-61.8997`
- `market_context_high->equity_24h` score `-21.9439` n `87` status `ready` deltaP `-33.5061` edge `-1.0485` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
