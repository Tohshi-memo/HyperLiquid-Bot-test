# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T04:37:30.223531+00:00`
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

- `news_risk_high->unknown_4h` score `718.4842` n `39` status `ready` deltaP `-0.3752` edge `59.8834` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `553.7932` n `45` status `ready` deltaP `3.125` edge `46.1286` maxDD `0.0`
- `market_context_high->unknown_4h` score `316.8682` n `50` status `ready` deltaP `7.3171` edge `26.3569` maxDD `0.0`
- `market_context_high->unknown_1h` score `81.921` n `50` status `ready` deltaP `2.521` edge `6.817` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.7687` n `45` status `ready` deltaP `33.6458` edge `1.1158` maxDD `-0.7506`
- `market_context_high->equity_24h` score `15.1521` n `45` status `ready` deltaP `31.0764` edge `1.0555` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `12.7817` n `45` status `ready` deltaP `24.2361` edge `0.9619` maxDD `-3.3331`
- `market_context_high->metal_24h` score `3.7505` n `45` status `ready` deltaP `27.6389` edge `0.1753` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.7225` n `45` status `ready` deltaP `31.6667` edge `0.1035` maxDD `-0.0187`
- `market_context_high->fx_4h` score `2.4267` n `50` status `ready` deltaP `29.8841` edge `0.0243` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1399` n `50` status `ready` deltaP `19.5427` edge `0.0703` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7552` n `50` status `ready` deltaP `15.1437` edge `0.0879` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6453` n `39` status `ready` deltaP `21.3376` edge `0.029` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.1991` n `50` status `ready` deltaP `3.2012` edge `0.3979` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.1346` n `39` status `ready` deltaP `18.3005` edge `0.0566` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `1.02` n `50` status `ready` deltaP `8.1159` edge `0.1631` maxDD `-3.5821`
- `market_context_high->fx_24h` score `0.9813` n `45` status `ready` deltaP `21.3889` edge `0.0204` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8418` n `39` status `ready` deltaP `15.1149` edge `0.004` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.7651` n `50` status `ready` deltaP `5.9042` edge `0.1266` maxDD `-2.4297`
- `market_context_high->fx_1h` score `0.4862` n `50` status `ready` deltaP `12.1497` edge `0.0031` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
