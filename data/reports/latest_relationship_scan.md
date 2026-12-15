# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T23:22:29.276667+00:00`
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

- `news_risk_high->unknown_4h` score `748.0817` n `39` status `ready` deltaP `2.0638` edge `62.3336` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `715.3993` n `48` status `ready` deltaP `4.8611` edge `59.5842` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.5481` n `48` status `ready` deltaP `9.7561` edge `31.8973` maxDD `0.0`
- `market_context_high->unknown_1h` score `171.468` n `48` status `ready` deltaP `3.518` edge `14.2726` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.8321` n `48` status `ready` deltaP `41.6667` edge `1.6909` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.2208` n `48` status `ready` deltaP `35.243` edge `1.6665` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.3507` n `48` status `ready` deltaP `40.2777` edge `1.5289` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1194` n `39` status `ready` deltaP `45.3259` edge `0.3804` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2002` n `48` status `ready` deltaP `42.7083` edge `0.1501` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4452` n `48` status `ready` deltaP `29.9796` edge `0.0252` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4379` n `48` status `ready` deltaP `22.743` edge `0.2152` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.0525` n `48` status `ready` deltaP `9.5528` edge `0.1938` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9496` n `48` status `ready` deltaP `24.6528` edge `0.0353` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.7318` n `48` status `ready` deltaP `15.7012` edge `0.0619` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.729` n `48` status `ready` deltaP `15.8059` edge `0.0813` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.3732` n `39` status `ready` deltaP `18.7461` edge `0.0236` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0483` n `39` status `ready` deltaP `17.6908` edge `0.0496` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9015` n `39` status `ready` deltaP `15.8771` edge `0.0039` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7673` n `48` status `ready` deltaP `1.4228` edge `0.3544` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6283` n `48` status `ready` deltaP `14.733` edge `0.0041` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
