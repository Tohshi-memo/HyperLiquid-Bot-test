# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T00:37:43.518697+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8607`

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

- `news_risk_high->unknown_4h` score `749.0045` n `39` status `ready` deltaP `2.0638` edge `62.4105` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `728.4805` n `48` status `ready` deltaP `4.8611` edge `60.6743` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.4709` n `48` status `ready` deltaP `9.7561` edge `31.9742` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.6032` n `48` status `ready` deltaP `3.518` edge `14.3672` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `23.0269` n `48` status `ready` deltaP `42.3611` edge `1.7025` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.5772` n `48` status `ready` deltaP `36.1111` edge `1.7064` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.7554` n `48` status `ready` deltaP `41.1458` edge `1.575` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1249` n `39` status `ready` deltaP `45.3259` edge `0.3811` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2867` n `48` status `ready` deltaP `43.5764` edge `0.1554` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4652` n `48` status `ready` deltaP `22.743` edge `0.2187` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4428` n `48` status `ready` deltaP `29.9796` edge `0.025` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.0561` n `48` status `ready` deltaP `9.5528` edge `0.1941` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9304` n `48` status `ready` deltaP `24.6528` edge `0.0337` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8287` n `48` status `ready` deltaP `16.4634` edge `0.0649` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7853` n `48` status `ready` deltaP `16.1053` edge `0.084` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4701` n `39` status `ready` deltaP `19.5083` edge `0.0266` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0111` n `39` status `ready` deltaP `17.081` edge `0.0489` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8991` n `39` status `ready` deltaP `15.8771` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8367` n `48` status `ready` deltaP `1.4228` edge `0.3633` maxDD `-13.5743`
- `market_context_high->equity_4h` score `0.6352` n `48` status `ready` deltaP `3.5061` edge `0.1351` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
