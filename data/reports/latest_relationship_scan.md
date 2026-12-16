# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T04:52:24.196956+00:00`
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

- `market_context_high->unknown_24h` score `796.3585` n `45` status `ready` deltaP `4.8611` edge `66.3308` maxDD `0.0`
- `news_risk_high->unknown_4h` score `752.1425` n `39` status `ready` deltaP `2.0638` edge `62.672` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `391.0133` n `45` status `ready` deltaP `9.7561` edge `32.5194` maxDD `0.0`
- `market_context_high->unknown_1h` score `199.1093` n `45` status `ready` deltaP `2.6847` edge `16.5816` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.3339` n `45` status `ready` deltaP `40.7639` edge `1.6554` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.1211` n `45` status `ready` deltaP `36.1459` edge `1.6477` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.5677` n `45` status `ready` deltaP `42.1875` edge `1.544` maxDD `-5.197`
- `news_risk_high->unknown_24h` score `8.3199` n `39` status `ready` deltaP `-2.8312` edge `0.7219` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.9644` n `39` status `ready` deltaP `43.5898` edge `0.3721` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.327` n `45` status `ready` deltaP `44.3056` edge `0.1557` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.348` n `45` status `ready` deltaP `20.625` edge `0.2178` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3119` n `45` status `ready` deltaP `28.8685` edge `0.0215` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1977` n `45` status `ready` deltaP `20.044` edge `0.0717` maxDD `-0.108`
- `market_context_high->crypto_alt_1h` score `1.7404` n `45` status `ready` deltaP `16.4138` edge `0.0782` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.6228` n `45` status `ready` deltaP `22.0833` edge `0.0252` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.6217` n `39` status `ready` deltaP `20.7278` edge `0.0311` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.9023` n `39` status `ready` deltaP `15.7091` edge `0.0441` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8811` n `39` status `ready` deltaP `15.8771` edge `0.0022` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7554` n `45` status `ready` deltaP `5.4438` edge `0.147` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.7359` n `45` status `ready` deltaP `16.8164` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
