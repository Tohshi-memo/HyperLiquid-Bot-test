# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T12:37:33.450668+00:00`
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

- `market_context_high->unknown_24h` score `404.483` n `31` status `ready` deltaP `2.253` edge `33.6919` maxDD `0.0`
- `market_context_high->unknown_4h` score `326.1423` n `33` status `ready` deltaP `2.0002` edge `27.1757` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.799` n `49` status `ready` deltaP `45.0041` edge `5.6282` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `55.6527` n `49` status `ready` deltaP `37.6083` edge `4.387` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3567` n `31` status `ready` deltaP `45.7539` edge `2.2247` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.8966` n `33` status `ready` deltaP `47.4455` edge `1.3695` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.118` n `49` status `ready` deltaP `39.6315` edge `1.1795` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `16.9511` n `31` status `ready` deltaP `34.3825` edge `1.1904` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `14.0587` n `49` status `ready` deltaP `33.0979` edge `1.0044` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.3981` n `49` status `ready` deltaP `30.0491` edge `0.7458` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `8.6564` n `49` status `ready` deltaP `60.8708` edge `0.3198` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `8.5625` n `33` status `ready` deltaP `26.2149` edge `0.5895` maxDD `-2.0577`
- `market_context_high->crypto_major_24h` score `7.8149` n `31` status `ready` deltaP `15.6426` edge `0.7936` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `7.0017` n `49` status `ready` deltaP `1.7169` edge `0.5874` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.454` n `49` status `ready` deltaP `44.523` edge `0.1719` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2649` n `49` status `ready` deltaP `33.9547` edge `0.2613` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1096` n `49` status `ready` deltaP `44.4033` edge `0.0654` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0302` n `33` status `ready` deltaP `12.7019` edge `0.2814` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.47` n `31` status `ready` deltaP `26.8798` edge `0.1487` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4331` n `49` status `ready` deltaP `30.6838` edge `0.0163` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
