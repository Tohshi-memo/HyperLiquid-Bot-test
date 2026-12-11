# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T14:07:30.489276+00:00`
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

- `market_context_high->unknown_24h` score `401.7002` n `31` status `ready` deltaP `2.253` edge `33.46` maxDD `0.0`
- `market_context_high->unknown_4h` score `329.0811` n `33` status `ready` deltaP `2.0002` edge `27.4206` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `68.323` n `49` status `ready` deltaP `45.0041` edge `5.5052` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `54.0879` n `49` status `ready` deltaP `37.6083` edge `4.2566` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3207` n `31` status `ready` deltaP `45.7539` edge `2.2217` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.6186` n `33` status `ready` deltaP `46.8357` edge `1.3504` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.082` n `49` status `ready` deltaP `39.6315` edge `1.1765` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `15.3863` n `31` status `ready` deltaP `34.3825` edge `1.06` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `13.7807` n `49` status `ready` deltaP `32.4881` edge `0.9853` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.9757` n `49` status `ready` deltaP `29.1345` edge `0.7167` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `8.9256` n `49` status `ready` deltaP `61.9107` edge `0.3353` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `8.1402` n `33` status `ready` deltaP `25.3003` edge `0.5604` maxDD `-2.0577`
- `market_context_high->crypto_major_24h` score `6.3389` n `31` status `ready` deltaP `15.6426` edge `0.6706` maxDD `-16.7312`
- `news_risk_high->index_24h` score `5.4708` n `49` status `ready` deltaP `44.523` edge `0.1733` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.3537` n `49` status `ready` deltaP `33.9547` edge `0.2687` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1216` n `49` status `ready` deltaP `44.4033` edge `0.0664` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.1081` n `33` status `ready` deltaP `13.3007` edge `0.2839` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4868` n `31` status `ready` deltaP `26.8798` edge `0.1501` maxDD `-0.432`
- `news_risk_high->unknown_1h` score `2.7273` n `49` status `ready` deltaP `1.7169` edge `0.2312` maxDD `-0.5632`
- `news_risk_high->fx_4h` score `2.5025` n `49` status `ready` deltaP `31.446` edge `0.017` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
