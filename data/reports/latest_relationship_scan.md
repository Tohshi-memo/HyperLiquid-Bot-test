# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T12:52:30.473140+00:00`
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

- `market_context_high->unknown_24h` score `408.4682` n `31` status `ready` deltaP `2.253` edge `34.024` maxDD `0.0`
- `market_context_high->unknown_4h` score `325.8159` n `33` status `ready` deltaP `2.0002` edge `27.1485` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.5734` n `49` status `ready` deltaP `45.0041` edge `5.6094` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `55.4151` n `49` status `ready` deltaP `37.6083` edge `4.3672` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3603` n `31` status `ready` deltaP `45.7539` edge `2.225` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.8448` n `33` status `ready` deltaP `47.2931` edge `1.3662` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.1216` n `49` status `ready` deltaP `39.6315` edge `1.1798` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `16.7135` n `31` status `ready` deltaP `34.3825` edge `1.1706` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `14.0069` n `49` status `ready` deltaP `32.9455` edge `1.0011` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.3295` n `49` status `ready` deltaP `29.8967` edge `0.7411` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `8.7026` n `49` status `ready` deltaP `61.0441` edge `0.3225` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `8.4939` n `33` status `ready` deltaP `26.0625` edge `0.5848` maxDD `-2.0577`
- `market_context_high->crypto_major_24h` score `7.5893` n `31` status `ready` deltaP `15.6426` edge `0.7748` maxDD `-16.7312`
- `news_risk_high->index_24h` score `5.4576` n `49` status `ready` deltaP `44.523` edge `0.1722` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2805` n `49` status `ready` deltaP `33.9547` edge `0.2626` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1132` n `49` status `ready` deltaP `44.4033` edge `0.0657` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0278` n `33` status `ready` deltaP `12.7019` edge `0.2812` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4736` n `31` status `ready` deltaP `26.8798` edge `0.149` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4343` n `49` status `ready` deltaP `30.6838` edge `0.0164` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3663` n `49` status `ready` deltaP `9.2387` edge `0.264` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
