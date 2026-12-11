# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T16:52:38.506149+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10038`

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

- `market_context_high->unknown_24h` score `443.8646` n `31` status `ready` deltaP `2.253` edge `36.9737` maxDD `0.0`
- `market_context_high->unknown_4h` score `343.4151` n `33` status `ready` deltaP `2.0002` edge `28.6151` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `65.9542` n `49` status `ready` deltaP `45.0041` edge `5.3078` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `51.5331` n `49` status `ready` deltaP `37.6083` edge `4.0437` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3915` n `31` status `ready` deltaP `45.7539` edge `2.2276` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.3678` n `33` status `ready` deltaP `46.8357` edge `1.3295` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.1528` n `49` status `ready` deltaP `39.6315` edge `1.1824` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `13.9569` n `49` status `ready` deltaP `1.4175` edge `1.169` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `13.5299` n `49` status `ready` deltaP `32.4881` edge `0.9644` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `12.8315` n `31` status `ready` deltaP `34.3825` edge `0.8471` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `9.6359` n `49` status `ready` deltaP `28.982` edge `0.6894` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.2485` n `49` status `ready` deltaP `63.8171` edge `0.3495` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.8004` n `33` status `ready` deltaP `25.1478` edge `0.5331` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.6309` n `49` status `ready` deltaP `33.9547` edge `0.2918` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4888` n `49` status `ready` deltaP `44.523` edge `0.1748` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2584` n `49` status `ready` deltaP `45.318` edge `0.0717` maxDD `-0.183`
- `market_context_high->crypto_major_24h` score `3.9701` n `31` status `ready` deltaP `15.6426` edge `0.4732` maxDD `-16.7312`
- `market_context_high->crypto_major_1h` score `3.9247` n `33` status `ready` deltaP `12.5522` edge `0.2736` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.5048` n `31` status `ready` deltaP `26.8798` edge `0.1516` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7726` n `31` status `ready` deltaP `14.245` edge `0.1831` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
