# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T04:52:31.023424+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10718`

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

- `news_risk_high->unknown_4h` score `718.4326` n `39` status `ready` deltaP `-0.3752` edge `59.8791` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `545.9716` n `44` status `ready` deltaP `3.125` edge `45.4768` maxDD `0.0`
- `market_context_high->unknown_4h` score `335.0182` n `49` status `ready` deltaP `7.3171` edge `27.8694` maxDD `0.0`
- `market_context_high->unknown_1h` score `85.8554` n `49` status `ready` deltaP `2.4258` edge `7.1455` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.8473` n `44` status `ready` deltaP `33.4438` edge `1.1237` maxDD `-0.7506`
- `market_context_high->equity_24h` score `14.9344` n `44` status `ready` deltaP `31.25` edge `1.0362` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `13.8508` n `44` status `ready` deltaP `26.1048` edge `1.0181` maxDD `-1.6983`
- `market_context_high->metal_24h` score `3.9418` n `44` status `ready` deltaP `29.356` edge `0.1798` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.9216` n `44` status `ready` deltaP `33.8384` edge `0.1056` maxDD `-0.0179`
- `market_context_high->fx_4h` score `2.4054` n `49` status `ready` deltaP `29.5576` edge `0.0247` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.0923` n `49` status `ready` deltaP `19.0829` edge `0.0694` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.6671` n `39` status `ready` deltaP `21.49` edge `0.0298` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4711` n `49` status `ready` deltaP `14.3682` edge `0.0694` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.1243` n `39` status `ready` deltaP `18.1481` edge `0.0563` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9972` n `49` status `ready` deltaP `2.3333` edge `0.3778` maxDD `-13.5743`
- `market_context_high->fx_24h` score `0.9431` n `44` status `ready` deltaP `20.8333` edge `0.0192` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8406` n `39` status `ready` deltaP `15.1149` edge `0.0039` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7902` n `49` status `ready` deltaP `7.1771` edge `0.1399` maxDD `-3.5821`
- `market_context_high->crypto_major_1h` score `0.5965` n `49` status `ready` deltaP `5.1968` edge `0.1097` maxDD `-2.4297`
- `market_context_high->fx_1h` score `0.5473` n `49` status `ready` deltaP `13.2653` edge `0.0035` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
