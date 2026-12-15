# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T19:37:36.975197+00:00`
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

- `news_risk_high->unknown_4h` score `741.5671` n `39` status `ready` deltaP `2.2162` edge `61.7897` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `717.7955` n `48` status `ready` deltaP `4.5139` edge `59.7862` maxDD `0.0`
- `market_context_high->unknown_4h` score `377.0335` n `48` status `ready` deltaP `9.9085` edge `31.3534` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.6295` n `48` status `ready` deltaP `3.9671` edge `13.8664` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5587` n `48` status `ready` deltaP `40.7986` edge `1.6739` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.4077` n `48` status `ready` deltaP `32.9861` edge `1.5773` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.6092` n `48` status `ready` deltaP `37.6736` edge `1.4512` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1046` n `39` status `ready` deltaP `45.3259` edge `0.3785` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0111` n `48` status `ready` deltaP `40.4514` edge `0.1409` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.4461` n `48` status `ready` deltaP `11.3821` edge `0.2144` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4426` n `48` status `ready` deltaP `23.0902` edge `0.2135` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3404` n `48` status `ready` deltaP `28.7601` edge `0.0246` maxDD `-0.0372`
- `market_context_high->fx_24h` score `1.9904` n `48` status `ready` deltaP `24.6528` edge `0.0387` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.7779` n `48` status `ready` deltaP `16.1585` edge `0.0627` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7314` n `48` status `ready` deltaP `15.8059` edge `0.0815` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4193` n `39` status `ready` deltaP `19.2034` edge `0.0244` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.181` n `39` status `ready` deltaP `19.6725` edge `0.0534` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9749` n `48` status `ready` deltaP `2.4899` edge `0.3739` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.7968` n `39` status `ready` deltaP `14.6576` edge `0.0033` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6275` n `48` status `ready` deltaP `14.733` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
