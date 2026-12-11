# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T21:52:25.638656+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9168`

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

- `market_context_high->unknown_24h` score `492.8639` n `31` status `ready` deltaP `2.0833` edge `41.0581` maxDD `0.0`
- `market_context_high->unknown_4h` score `356.7775` n `33` status `ready` deltaP `1.3904` edge `29.7327` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `62.537` n `49` status `ready` deltaP `44.9193` edge `5.0236` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `47.743` n `49` status `ready` deltaP `37.1528` edge `3.7309` maxDD `0.0`
- `market_context_high->equity_24h` score `29.6098` n `31` status `ready` deltaP `44.0972` edge `2.1735` maxDD `0.0`
- `news_risk_high->unknown_1h` score `23.8919` n `49` status `ready` deltaP `0.5193` edge `2.0029` maxDD `-0.5632`
- `market_context_high->crypto_major_4h` score `17.1247` n `33` status `ready` deltaP `44.7016` edge `1.1568` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.3711` n `49` status `ready` deltaP `37.9748` edge `1.1283` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.2868` n `49` status `ready` deltaP `30.354` edge `0.7917` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `9.1225` n `49` status `ready` deltaP `62.5425` edge `0.3475` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `9.0415` n `31` status `ready` deltaP `33.927` edge `0.5343` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `7.2141` n `49` status `ready` deltaP `27.0003` edge `0.5008` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.1042` n `49` status `ready` deltaP `33.8861` edge `0.3317` maxDD `-0.5806`
- `market_context_high->crypto_alt_4h` score `5.3786` n `33` status `ready` deltaP `23.1661` edge `0.3445` maxDD `-2.0577`
- `news_risk_high->index_24h` score `5.1905` n `49` status `ready` deltaP `41.6631` edge `0.169` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2448` n `49` status `ready` deltaP `45.0131` edge `0.0726` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.566` n `33` status `ready` deltaP `11.3546` edge `0.2517` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.2064` n `31` status `ready` deltaP `24.0199` edge `0.1458` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.6466` n `31` status `ready` deltaP `12.9704` edge `0.1811` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.5937` n `49` status `ready` deltaP `32.3606` edge `0.0185` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
