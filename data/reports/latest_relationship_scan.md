# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T13:07:37.057000+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9943`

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

- `market_context_high->unknown_24h` score `412.4234` n `31` status `ready` deltaP `2.253` edge `34.3536` maxDD `0.0`
- `market_context_high->unknown_4h` score `325.5759` n `33` status `ready` deltaP `2.0002` edge `27.1285` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.343` n `49` status `ready` deltaP `45.0041` edge `5.5902` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `55.1655` n `49` status `ready` deltaP `37.6083` edge `4.3464` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3639` n `31` status `ready` deltaP `45.7539` edge `2.2253` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.7798` n `33` status `ready` deltaP `47.1406` edge `1.3618` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.1252` n `49` status `ready` deltaP `39.6315` edge `1.1801` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `16.4639` n `31` status `ready` deltaP `34.3825` edge `1.1498` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `13.9419` n `49` status `ready` deltaP `32.793` edge `0.9967` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.2417` n `49` status `ready` deltaP `29.7442` edge `0.7348` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `8.7501` n `49` status `ready` deltaP `61.2174` edge `0.3253` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `8.4061` n `33` status `ready` deltaP `25.91` edge `0.5785` maxDD `-2.0577`
- `market_context_high->crypto_major_24h` score `7.3589` n `31` status `ready` deltaP `15.6426` edge `0.7556` maxDD `-16.7312`
- `news_risk_high->index_24h` score `5.4612` n `49` status `ready` deltaP `44.523` edge `0.1725` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2925` n `49` status `ready` deltaP `33.9547` edge `0.2636` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1132` n `49` status `ready` deltaP `44.4033` edge `0.0657` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0518` n `33` status `ready` deltaP `12.8516` edge `0.2822` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4772` n `31` status `ready` deltaP `26.8798` edge `0.1493` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4477` n `49` status `ready` deltaP `30.8363` edge `0.0165` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3902` n `49` status `ready` deltaP `9.3884` edge `0.265` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
