# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T00:52:27.734202+00:00`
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

- `news_risk_high->unknown_4h` score `749.0129` n `39` status `ready` deltaP `2.0638` edge `62.4112` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `730.7341` n `48` status `ready` deltaP `4.8611` edge `60.8621` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.4793` n `48` status `ready` deltaP `9.7561` edge `31.9749` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.326` n `48` status `ready` deltaP `3.3683` edge `14.3451` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `23.0389` n `48` status `ready` deltaP `42.3611` edge `1.7035` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.6431` n `48` status `ready` deltaP `36.2847` edge `1.7137` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.8315` n `48` status `ready` deltaP `41.3194` edge `1.5836` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1249` n `39` status `ready` deltaP `45.3259` edge `0.3811` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3028` n `48` status `ready` deltaP `43.75` edge `0.1563` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4698` n `48` status `ready` deltaP `22.743` edge `0.2193` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4282` n `48` status `ready` deltaP `29.8272` edge `0.0248` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.0525` n `48` status `ready` deltaP `9.5528` edge `0.1938` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9105` n `48` status `ready` deltaP `24.4792` edge `0.0332` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8457` n `48` status `ready` deltaP `16.6159` edge `0.0653` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7577` n `48` status `ready` deltaP `15.9556` edge `0.0827` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4871` n `39` status `ready` deltaP `19.6608` edge `0.027` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0008` n `39` status `ready` deltaP `16.9286` edge `0.0486` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8845` n `39` status `ready` deltaP `15.7247` edge `0.0035` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8547` n `48` status `ready` deltaP `1.4228` edge `0.3656` maxDD `-13.5743`
- `market_context_high->equity_4h` score `0.6376` n `48` status `ready` deltaP `3.5061` edge `0.1354` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
