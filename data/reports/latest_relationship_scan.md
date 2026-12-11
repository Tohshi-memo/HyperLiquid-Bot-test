# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T04:22:29.619033+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10952`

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

- `market_context_high->unknown_24h` score `531.159` n `31` status `ready` deltaP `3.2929` edge `44.2413` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `75.0874` n `49` status `ready` deltaP `45.0041` edge `6.0689` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `61.2927` n `49` status `ready` deltaP `37.6083` edge `4.857` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8663` n `31` status `ready` deltaP `45.7539` edge `2.1005` maxDD `0.0`
- `news_risk_high->unknown_1h` score `28.7972` n `49` status `ready` deltaP `2.166` edge `2.4007` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `22.5911` n `31` status `ready` deltaP `34.3825` edge `1.6604` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.3545` n `31` status `ready` deltaP `54.1159` edge `1.5021` maxDD `0.0`
- `market_context_high->unknown_4h` score `18.4276` n `31` status `ready` deltaP `2.8718` edge `1.527` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.6276` n `49` status `ready` deltaP `39.6315` edge `1.0553` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1891` n `49` status `ready` deltaP `33.7077` edge `1.0112` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `13.1033` n `31` status `ready` deltaP `15.6426` edge `1.2343` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.6964` n `49` status `ready` deltaP `30.6589` edge `0.7666` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.1291` n `31` status `ready` deltaP `31.7123` edge `0.6834` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.9304` n `49` status `ready` deltaP `55.1516` edge `0.2141` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.3525` n `49` status `ready` deltaP `33.9547` edge `0.2686` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1912` n `49` status `ready` deltaP `44.523` edge `0.15` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.9784` n `31` status `ready` deltaP `17.061` edge `0.3298` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1024` n `49` status `ready` deltaP `44.4033` edge `0.0648` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2072` n `31` status `ready` deltaP `26.8798` edge `0.1268` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.7814` n `31` status `ready` deltaP `19.0893` edge `0.1569` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
