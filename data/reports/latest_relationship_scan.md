# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T14:37:32.722002+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10023`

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

- `market_context_high->unknown_24h` score `409.1342` n `31` status `ready` deltaP `2.253` edge `34.0795` maxDD `0.0`
- `market_context_high->unknown_4h` score `329.8191` n `33` status `ready` deltaP `2.0002` edge `27.4821` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `67.879` n `49` status `ready` deltaP `45.0041` edge `5.4682` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `53.6031` n `49` status `ready` deltaP `37.6083` edge `4.2162` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3375` n `31` status `ready` deltaP `45.7539` edge `2.2231` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.5418` n `33` status `ready` deltaP `46.8357` edge `1.344` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.0988` n `49` status `ready` deltaP `39.6315` edge `1.1779` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `14.9015` n `31` status `ready` deltaP `34.3825` edge `1.0196` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `13.7039` n `49` status `ready` deltaP `32.4881` edge `0.9789` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.8639` n `49` status `ready` deltaP `28.982` edge `0.7084` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `8.9929` n `49` status `ready` deltaP `62.2573` edge `0.3386` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `8.0284` n `33` status `ready` deltaP `25.1478` edge `0.5521` maxDD `-2.0577`
- `market_context_high->crypto_major_24h` score `5.8949` n `31` status `ready` deltaP `15.6426` edge `0.6336` maxDD `-16.7312`
- `news_risk_high->index_24h` score `5.4804` n `49` status `ready` deltaP `44.523` edge `0.1741` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.3993` n `49` status `ready` deltaP `33.9547` edge `0.2725` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1288` n `49` status `ready` deltaP `44.4033` edge `0.067` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0877` n `33` status `ready` deltaP `13.3007` edge `0.2822` maxDD `-1.0848`
- `news_risk_high->unknown_1h` score `3.5445` n `49` status `ready` deltaP `1.7169` edge `0.2993` maxDD `-0.5632`
- `market_context_high->index_24h` score `3.4964` n `31` status `ready` deltaP `26.8798` edge `0.1509` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5293` n `49` status `ready` deltaP `31.7509` edge `0.0172` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
