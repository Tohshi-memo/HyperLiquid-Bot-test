# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T21:22:25.092444+00:00`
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

- `news_risk_high->unknown_4h` score `745.5305` n `39` status `ready` deltaP `2.0638` edge `62.121` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `712.9379` n `48` status `ready` deltaP `4.5139` edge `59.3814` maxDD `0.0`
- `market_context_high->unknown_4h` score `380.9969` n `48` status `ready` deltaP `9.7561` edge `31.6847` maxDD `0.0`
- `market_context_high->unknown_1h` score `170.3051` n `48` status `ready` deltaP `3.9671` edge `14.1727` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.6139` n `48` status `ready` deltaP `40.7986` edge `1.6785` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.7525` n `48` status `ready` deltaP `34.2014` edge `1.6134` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.8611` n `48` status `ready` deltaP `38.8889` edge `1.4754` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1155` n `39` status `ready` deltaP `45.3259` edge `0.3799` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0781` n `48` status `ready` deltaP `41.3194` edge `0.1437` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4059` n `48` status `ready` deltaP `22.743` edge `0.2111` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3416` n `48` status `ready` deltaP `28.7601` edge `0.0247` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.2179` n `48` status `ready` deltaP `10.315` edge `0.2025` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9688` n `48` status `ready` deltaP `24.6528` edge `0.0369` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.7112` n `48` status `ready` deltaP `15.5488` edge `0.0612` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7038` n `48` status `ready` deltaP `15.6562` edge `0.0802` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.3526` n `39` status `ready` deltaP `18.5937` edge `0.0229` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1328` n `39` status `ready` deltaP `18.9103` edge `0.0523` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.798` n `39` status `ready` deltaP `14.6576` edge `0.0034` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.772` n `48` status `ready` deltaP `1.4228` edge `0.355` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6197` n `48` status `ready` deltaP `14.5833` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
