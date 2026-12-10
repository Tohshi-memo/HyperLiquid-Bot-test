# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T07:37:26.805585+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10149`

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

- `news_risk_high->crypto_major_24h` score `80.794` n `49` status `ready` deltaP `45.2665` edge `6.5427` maxDD `-7.9314`
- `news_risk_high->unknown_24h` score `79.9715` n `49` status `ready` deltaP `3.2986` edge `6.6423` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `69.6606` n `49` status `ready` deltaP `40.9722` edge `5.5319` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.3956` n `31` status `ready` deltaP `51.2195` edge `1.4415` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.9187` n `49` status `ready` deltaP `43.0095` edge `1.2237` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.2302` n `49` status `ready` deltaP `30.8113` edge `0.9506` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.7049` n `49` status `ready` deltaP `27.6101` edge `0.7043` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.1376` n `31` status `ready` deltaP `28.6635` edge `0.6211` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2666` n `49` status `ready` deltaP `41.3513` edge `0.3788` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7529` n `49` status `ready` deltaP `49.1284` edge `0.1661` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.4765` n `49` status `ready` deltaP `48.8273` edge `0.1351` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8213` n `31` status `ready` deltaP `16.6119` edge `0.3197` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2934` n `49` status `ready` deltaP `45.4704` edge `0.0736` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3737` n `49` status `ready` deltaP `30.2265` edge `0.0144` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2703` n `49` status `ready` deltaP `9.2387` edge `0.256` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.6926` n `31` status `ready` deltaP `21.9316` edge `0.026` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.6261` n `31` status `ready` deltaP `15.5832` edge `0.084` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.5939` n `31` status `ready` deltaP `19.5712` edge `0.0206` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5757` n `49` status `ready` deltaP `22.7663` edge `0.0145` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3465` n `49` status `ready` deltaP `18.016` edge `0.0189` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
