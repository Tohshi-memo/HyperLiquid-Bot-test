# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T20:52:29.749163+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `481.2791` n `31` status `ready` deltaP `2.0833` edge `40.0927` maxDD `0.0`
- `market_context_high->unknown_4h` score `344.5939` n `33` status `ready` deltaP `1.3904` edge `28.7174` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `63.1706` n `49` status `ready` deltaP `44.9193` edge `5.0764` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `48.4692` n `49` status `ready` deltaP `37.5` edge `3.7891` maxDD `0.0`
- `market_context_high->equity_24h` score `29.8177` n `31` status `ready` deltaP `44.7917` edge `2.1862` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `17.7119` n `33` status `ready` deltaP `45.0065` edge `1.2037` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.5791` n `49` status `ready` deltaP `38.6693` edge `1.141` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `12.4631` n `49` status `ready` deltaP `0.5193` edge `1.0505` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `11.874` n `49` status `ready` deltaP `30.6589` edge `0.8386` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `9.7676` n `31` status `ready` deltaP `34.2742` edge `0.5925` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.2045` n `49` status `ready` deltaP `63.237` edge `0.3497` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `7.8707` n `49` status `ready` deltaP `27.1528` edge `0.5545` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `6.0352` n `33` status `ready` deltaP `23.3186` edge `0.3982` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.9962` n `49` status `ready` deltaP `33.8861` edge `0.3227` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.264` n `49` status `ready` deltaP `42.3575` edge `0.1705` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.24` n `49` status `ready` deltaP `45.0131` edge `0.0722` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7064` n `33` status `ready` deltaP `11.9534` edge `0.2594` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.2799` n `31` status `ready` deltaP `24.7143` edge `0.1473` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7286` n `31` status `ready` deltaP `13.6649` edge `0.1833` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.6314` n `49` status `ready` deltaP `32.818` edge `0.0186` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
