# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T10:52:27.713694+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9967`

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

- `market_context_high->unknown_24h` score `391.0158` n `31` status `ready` deltaP `1.7331` edge `32.5731` maxDD `0.0`
- `market_context_high->unknown_4h` score `335.5359` n `33` status `ready` deltaP `2.0002` edge `27.9585` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `71.0986` n `49` status `ready` deltaP `45.0041` edge `5.7365` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `57.0879` n `49` status `ready` deltaP `37.6083` edge `4.5066` maxDD `0.0`
- `market_context_high->equity_24h` score `30.2775` n `31` status `ready` deltaP `45.7539` edge `2.2181` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.115` n `33` status `ready` deltaP `48.3601` edge `1.3816` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `18.3863` n `31` status `ready` deltaP `34.3825` edge `1.31` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `17.0388` n `49` status `ready` deltaP `39.6315` edge `1.1729` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2771` n `49` status `ready` deltaP `34.0125` edge `1.0165` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7474` n `49` status `ready` deltaP `31.1162` edge `0.7678` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `9.1145` n `31` status `ready` deltaP `15.6426` edge `0.9019` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `8.9119` n `33` status `ready` deltaP `27.282` edge `0.6115` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `8.3397` n `49` status `ready` deltaP `59.6576` edge `0.3015` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.0933` n `49` status `ready` deltaP `1.7169` edge `0.5117` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.4216` n `49` status `ready` deltaP `44.523` edge `0.1692` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2061` n `49` status `ready` deltaP `33.9547` edge `0.2564` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1156` n `49` status `ready` deltaP `44.4033` edge `0.0659` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9427` n `33` status `ready` deltaP `12.4025` edge `0.2761` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4376` n `31` status `ready` deltaP `26.8798` edge `0.146` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4197` n `49` status `ready` deltaP `30.5314` edge `0.0162` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
