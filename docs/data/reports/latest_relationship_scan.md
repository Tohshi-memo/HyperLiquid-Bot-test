# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T09:37:24.802483+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6684`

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

- `market_context_high->unknown_4h` score `479.2472` n `76` status `ready` deltaP `2.4952` edge `39.9273` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `41.0875` n `76` status `ready` deltaP `43.9053` edge `3.3895` maxDD `-15.9928`
- `market_context_high->crypto_major_4h` score `17.8225` n `76` status `ready` deltaP `41.2388` edge `1.2745` maxDD `-3.8043`
- `market_context_high->equity_24h` score `17.0477` n `76` status `ready` deltaP `24.5979` edge `1.2763` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `16.7953` n `76` status `ready` deltaP `37.9477` edge `2.4597` maxDD `-38.7549`
- `market_context_high->commodity_24h` score `7.4212` n `76` status `ready` deltaP `41.5022` edge `0.4341` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `5.5507` n `76` status `ready` deltaP `23.2029` edge `0.8525` maxDD `-16.9775`
- `market_context_high->index_24h` score `4.331` n `76` status `ready` deltaP `29.6875` edge `0.163` maxDD `0.0`
- `market_context_high->equity_4h` score `3.0221` n `76` status `ready` deltaP `15.4525` edge `0.2447` maxDD `-2.67`
- `market_context_high->crypto_major_1h` score `1.2245` n `76` status `ready` deltaP `9.1869` edge `0.2221` maxDD `-7.4424`
- `market_context_high->fx_1h` score `0.5194` n `76` status `ready` deltaP `13.9694` edge `0.0018` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.3968` n `76` status `ready` deltaP `6.3623` edge `0.0669` maxDD `-1.0997`
- `market_context_high->index_4h` score `0.3041` n `76` status `ready` deltaP `5.0225` edge `0.0362` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.2937` n `76` status `ready` deltaP `0.2757` edge `0.1629` maxDD `-7.5005`
- `market_context_high->fx_4h` score `-0.0375` n `76` status `ready` deltaP `10.2937` edge `-0.0029` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.1065` n `76` status `ready` deltaP `6.0432` edge `0.0022` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.3307` n `76` status `ready` deltaP `0.0552` edge `0.0023` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.5608` n `76` status `ready` deltaP `15.0858` edge `0.0324` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.808` n `76` status `ready` deltaP `-3.057` edge `0.0007` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.836` n `76` status `ready` deltaP `-10.8572` edge `-0.0181` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
