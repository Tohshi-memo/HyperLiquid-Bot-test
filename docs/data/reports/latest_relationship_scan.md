# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T22:52:34.483762+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9132`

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

- `market_context_high->unknown_24h` score `504.2783` n `31` status `ready` deltaP `2.0833` edge `42.0093` maxDD `0.0`
- `market_context_high->unknown_4h` score `365.3767` n `33` status `ready` deltaP `1.3904` edge `30.4493` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `62.0162` n `49` status `ready` deltaP `44.9193` edge `4.9802` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `47.144` n `49` status `ready` deltaP `36.8056` edge `3.6833` maxDD `0.0`
- `news_risk_high->unknown_1h` score `32.1923` n `49` status `ready` deltaP `0.5193` edge `2.6946` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.4174` n `31` status `ready` deltaP `43.4028` edge `2.1621` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.4929` n `33` status `ready` deltaP `44.2443` edge `1.1072` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.1787` n `49` status `ready` deltaP `37.2804` edge `1.1169` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `10.655` n `49` status `ready` deltaP `29.8967` edge `0.7421` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `9.0322` n `49` status `ready` deltaP `61.8481` edge `0.3446` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.4425` n `31` status `ready` deltaP `33.5798` edge `0.4867` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.5684` n `49` status `ready` deltaP `26.8479` edge `0.448` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.217` n `49` status `ready` deltaP `33.8861` edge `0.3411` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1181` n `49` status `ready` deltaP `40.9686` edge `0.1676` maxDD `-0.1373`
- `market_context_high->crypto_alt_4h` score `4.7328` n `33` status `ready` deltaP `23.0137` edge `0.2917` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.2592` n `49` status `ready` deltaP `45.0131` edge `0.0738` maxDD `-0.183`
- `market_context_high->index_24h` score `3.134` n `31` status `ready` deltaP `23.3254` edge `0.1444` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `3.1077` n `33` status `ready` deltaP `10.7558` edge `0.2175` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.5937` n `49` status `ready` deltaP `32.3606` edge `0.0185` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.5562` n `31` status `ready` deltaP `12.276` edge `0.1782` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
