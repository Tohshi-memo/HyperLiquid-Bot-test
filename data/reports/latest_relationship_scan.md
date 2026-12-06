# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T07:22:35.459485+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4381`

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

- `market_context_high->unknown_4h` score `952.5011` n `50` status `ready` deltaP `3.6585` edge `79.3507` maxDD `0.0`
- `market_context_high->unknown_1h` score `244.2023` n `50` status `ready` deltaP `3.9341` edge `20.3326` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.2173` n `50` status `ready` deltaP `71.7014` edge `5.2901` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.3714` n `50` status `ready` deltaP `67.1875` edge `4.4997` maxDD `0.0`
- `market_context_high->equity_24h` score `29.1979` n `50` status `ready` deltaP `40.1042` edge `2.1658` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4777` n `50` status `ready` deltaP `49.9268` edge `1.7452` maxDD `-2.0587`
- `market_context_high->crypto_alt_4h` score `19.4302` n `50` status `ready` deltaP `44.7622` edge `1.3591` maxDD `-2.0662`
- `news_risk_high->crypto_major_4h` score `16.6934` n `49` status `ready` deltaP `37.5186` edge `1.2042` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.5614` n `49` status `ready` deltaP `32.3949` edge `0.9021` maxDD `-2.7028`
- `market_context_high->equity_4h` score `8.3923` n `50` status `ready` deltaP `36.6646` edge `0.4714` maxDD `-0.651`
- `market_context_high->index_24h` score `6.6552` n `50` status `ready` deltaP `44.4444` edge `0.2583` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0855` n `50` status `ready` deltaP `39.0208` edge `0.6124` maxDD `-3.3879`
- `news_risk_high->commodity_4h` score `3.5826` n `49` status `ready` deltaP `42.4807` edge `0.0396` maxDD `-0.2737`
- `market_context_high->crypto_major_1h` score `3.5196` n `50` status `ready` deltaP `11.5389` edge `0.32` maxDD `-5.6234`
- `news_risk_high->fx_4h` score `3.191` n `49` status `ready` deltaP `38.5515` edge `0.0272` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9898` n `53` status `ready` deltaP `12.1427` edge `0.2966` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1919` n `50` status `ready` deltaP `22.0549` edge `0.0633` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.718` n `50` status `ready` deltaP `7.7425` edge `0.2521` maxDD `-4.3431`
- `news_risk_high->crypto_alt_1h` score `1.6932` n `53` status `ready` deltaP `6.5727` edge `0.1936` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3486` n `49` status `ready` deltaP `20.6322` edge `0.0098` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
