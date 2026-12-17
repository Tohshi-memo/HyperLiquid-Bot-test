# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T19:22:46.504451+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9097`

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

- `market_context_high->unknown_24h` score `959.8782` n `33` status `ready` deltaP `3.4722` edge `79.9667` maxDD `0.0`
- `news_risk_high->unknown_4h` score `875.877` n `39` status `ready` deltaP `5.8748` edge `72.9578` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `657.3963` n `39` status `ready` deltaP `-4.2201` edge `54.8209` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `223.1199` n `38` status `ready` deltaP `-2.2224` edge `18.6576` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `187.2429` n `38` status `ready` deltaP `5.6177` edge `15.5853` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `12.9051` n `33` status `ready` deltaP `23.0745` edge `0.9876` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `9.6747` n `33` status `ready` deltaP `21.1648` edge `0.7434` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.8781` n `33` status `ready` deltaP `20.2652` edge `0.3566` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.3975` n `33` status `ready` deltaP `35.1957` edge `0.236` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.2773` n `33` status `ready` deltaP `23.8321` edge `0.156` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.7186` n `33` status `ready` deltaP `28.6932` edge `0.0598` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.3008` n `38` status `ready` deltaP `25.78` edge `0.0429` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.1705` n `39` status `ready` deltaP `27.2703` edge `0.1227` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.3206` n `38` status `ready` deltaP `15.8525` edge `0.0268` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0755` n `39` status `ready` deltaP `17.7064` edge `0.0062` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8916` n `38` status `ready` deltaP `11.5532` edge `0.0776` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.8824` n `39` status `ready` deltaP `16.0022` edge `0.001` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4429` n `39` status `ready` deltaP `10.0688` edge `0.0228` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1806` n `39` status `ready` deltaP `7.3277` edge `0.0` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.061` n `38` status `ready` deltaP `6.3703` edge `-0.0034` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
