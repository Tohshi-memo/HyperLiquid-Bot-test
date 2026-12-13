# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T05:52:32.611755+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8658`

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

- `market_context_high->unknown_24h` score `978.4566` n `33` status `ready` deltaP `2.2569` edge `81.523` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.6635` n `52` status `ready` deltaP `4.1745` edge `15.6213` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.5467` n `33` status `ready` deltaP `39.5833` edge `2.115` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.8205` n `33` status `ready` deltaP `37.5947` edge `1.1581` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `7.1868` n `33` status `ready` deltaP `14.9306` edge `0.746` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1699` n `52` status `ready` deltaP `14.6224` edge `0.2174` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9601` n `33` status `ready` deltaP `22.1118` edge `0.138` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.613` n `52` status `ready` deltaP `10.0141` edge `0.4748` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.5973` n `33` status `ready` deltaP `31.834` edge `0.0414` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1662` n `52` status `ready` deltaP `21.0952` edge `0.0605` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.1442` n `52` status `ready` deltaP `28.1777` edge `0.022` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7836` n `33` status `ready` deltaP `12.9735` edge `0.1892` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.787` n `52` status `ready` deltaP `7.9917` edge `0.0549` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.2817` n `52` status `ready` deltaP `0.7025` edge `0.0993` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2631` n `52` status `ready` deltaP `13.853` edge `0.0011` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2105` n `52` status `ready` deltaP `9.6154` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5982` n `52` status `ready` deltaP `-4.7444` edge `0.0015` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.8866` n `52` status `ready` deltaP `-1.5596` edge `0.0066` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.291` n `52` status `ready` deltaP `-3.8462` edge `-0.0004` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.9255` n `52` status `ready` deltaP `-14.9355` edge `-0.0034` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
