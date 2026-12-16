# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T01:22:26.611487+00:00`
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

- `news_risk_high->unknown_4h` score `749.0801` n `39` status `ready` deltaP `2.0638` edge `62.4168` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `735.2641` n `48` status `ready` deltaP `4.8611` edge `61.2396` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.5465` n `48` status `ready` deltaP `9.7561` edge `31.9805` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.2972` n `48` status `ready` deltaP `3.3683` edge `14.3427` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `23.0509` n `48` status `ready` deltaP `42.3611` edge `1.7045` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.7587` n `48` status `ready` deltaP `36.6319` edge `1.7262` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.9665` n `48` status `ready` deltaP `41.6666` edge `1.5986` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.121` n `39` status `ready` deltaP `45.3259` edge `0.3806` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3325` n `48` status `ready` deltaP `44.0972` edge `0.1578` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4784` n `48` status `ready` deltaP `22.743` edge `0.2204` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3978` n `48` status `ready` deltaP `29.5223` edge `0.0243` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.0453` n `48` status `ready` deltaP `9.5528` edge `0.1932` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.8846` n `48` status `ready` deltaP `24.3056` edge `0.0322` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8845` n `48` status `ready` deltaP `16.9207` edge `0.0665` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7158` n `48` status `ready` deltaP `15.6562` edge `0.0812` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5259` n `39` status `ready` deltaP `19.9656` edge `0.0282` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.9906` n `39` status `ready` deltaP `16.7762` edge `0.0483` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.8843` n `48` status `ready` deltaP `1.4228` edge `0.3694` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8541` n `39` status `ready` deltaP `15.4198` edge `0.003` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.6461` n `48` status `ready` deltaP `3.5061` edge `0.1365` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
