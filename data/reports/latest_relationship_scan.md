# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T16:52:36.317579+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9023`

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

- `market_context_high->unknown_24h` score `961.9146` n `33` status `ready` deltaP `3.4722` edge `80.1364` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.6856` n `39` status `ready` deltaP `5.1126` edge `72.8636` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.4327` n `39` status `ready` deltaP `-4.2201` edge `54.9906` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `258.5636` n `36` status `ready` deltaP `1.6938` edge `21.5689` maxDD `-1.3249`
- `market_context_high->unknown_1h` score `185.9721` n `38` status `ready` deltaP `5.468` edge `15.4804` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `14.604` n `33` status `ready` deltaP `24.8106` edge `1.1176` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `11.7984` n `33` status `ready` deltaP `22.9009` edge `0.9088` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.3168` n `33` status `ready` deltaP `21.1332` edge `0.4707` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.707` n `33` status `ready` deltaP `36.9318` edge `0.2641` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.6459` n `33` status `ready` deltaP `25.3946` edge `0.1763` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.8966` n `33` status `ready` deltaP `29.3876` edge `0.07` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.4799` n `39` status `ready` deltaP `29.0064` edge `0.1508` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.41` n `38` status `ready` deltaP `26.0794` edge `0.05` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3074` n `38` status `ready` deltaP `15.7028` edge `0.0267` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1922` n `39` status `ready` deltaP `18.9259` edge `0.0078` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1575` n `36` status `ready` deltaP `15.227` edge `0.0872` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `1.064` n `39` status `ready` deltaP `17.2217` edge `0.008` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4807` n `39` status `ready` deltaP `10.5262` edge `0.0246` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2546` n `39` status `ready` deltaP `8.3756` edge `0.0025` maxDD `-0.056`
- `market_context_high->metal_4h` score `0.1708` n `36` status `ready` deltaP `6.5379` edge `0.0095` maxDD `-0.8283`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
