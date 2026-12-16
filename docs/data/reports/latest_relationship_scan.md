# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T03:37:30.823109+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8559`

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

- `market_context_high->unknown_24h` score `755.5429` n `48` status `ready` deltaP `4.8611` edge `62.9295` maxDD `0.0`
- `news_risk_high->unknown_4h` score `748.5701` n `39` status `ready` deltaP `2.0638` edge `62.3743` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `384.0365` n `48` status `ready` deltaP `9.7561` edge `31.938` maxDD `0.0`
- `market_context_high->unknown_1h` score `173.2753` n `48` status `ready` deltaP `3.0689` edge `14.4262` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.9643` n `48` status `ready` deltaP `42.0139` edge `1.6996` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `15.1483` n `48` status `ready` deltaP `37.6736` edge `1.7692` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.3277` n `48` status `ready` deltaP `42.8819` edge `1.6368` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0094` n `39` status `ready` deltaP `44.1106` edge `0.3744` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.4101` n `48` status `ready` deltaP `45.1389` edge `0.1608` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4717` n `48` status `ready` deltaP `22.5694` edge `0.2207` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.381` n `48` status `ready` deltaP `29.5223` edge `0.0229` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.0095` n `48` status `ready` deltaP `17.9878` edge `0.0698` maxDD `-0.1143`
- `market_context_high->fx_24h` score `1.8522` n `48` status `ready` deltaP `24.3056` edge `0.0295` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `1.8305` n `48` status `ready` deltaP `8.6382` edge `0.1814` maxDD `-3.5821`
- `news_risk_high->metal_4h` score `1.6509` n `39` status `ready` deltaP `21.0327` edge `0.0315` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5083` n `48` status `ready` deltaP `14.758` edge `0.0699` maxDD `-2.0741`
- `market_context_high->crypto_major_4h` score `0.9784` n `48` status `ready` deltaP `2.0326` edge `0.3774` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `0.9101` n `39` status `ready` deltaP `15.7091` edge `0.0451` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8373` n `39` status `ready` deltaP `15.4198` edge `0.0016` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6088` n `48` status `ready` deltaP `14.4336` edge `0.0036` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
