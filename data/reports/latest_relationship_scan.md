# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T12:07:28.381600+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9982`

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

- `market_context_high->unknown_24h` score `396.632` n `31` status `ready` deltaP `2.0797` edge `33.0388` maxDD `0.0`
- `market_context_high->unknown_4h` score `325.9911` n `33` status `ready` deltaP `2.0002` edge `27.1631` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `70.189` n `49` status `ready` deltaP `45.0041` edge `5.6607` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `56.0763` n `49` status `ready` deltaP `37.6083` edge `4.4223` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3411` n `31` status `ready` deltaP `45.7539` edge `2.2234` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.9532` n `33` status `ready` deltaP `47.5979` edge `1.3732` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `17.3747` n `31` status `ready` deltaP `34.3825` edge `1.2257` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `17.1024` n `49` status `ready` deltaP `39.6315` edge `1.1782` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1153` n `49` status `ready` deltaP `33.2503` edge `1.0081` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.5088` n `49` status `ready` deltaP `30.354` edge `0.753` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.6733` n `33` status `ready` deltaP `26.5198` edge `0.5967` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `8.5675` n `49` status `ready` deltaP `60.5242` edge `0.3147` maxDD `-0.0059`
- `market_context_high->crypto_major_24h` score `8.2049` n `31` status `ready` deltaP `15.6426` edge `0.8261` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `7.1457` n `49` status `ready` deltaP `1.7169` edge `0.5994` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.4456` n `49` status `ready` deltaP `44.523` edge `0.1712` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2301` n `49` status `ready` deltaP `33.9547` edge `0.2584` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1084` n `49` status `ready` deltaP `44.4033` edge `0.0653` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9739` n `33` status `ready` deltaP `12.4025` edge `0.2787` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4616` n `31` status `ready` deltaP `26.8798` edge `0.148` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4197` n `49` status `ready` deltaP `30.5314` edge `0.0162` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
