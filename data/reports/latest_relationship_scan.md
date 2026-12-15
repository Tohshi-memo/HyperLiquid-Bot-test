# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T19:52:26.691528+00:00`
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

- `news_risk_high->unknown_4h` score `741.6847` n `39` status `ready` deltaP `2.2162` edge `61.7995` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `717.1295` n `48` status `ready` deltaP `4.5139` edge `59.7307` maxDD `0.0`
- `market_context_high->unknown_4h` score `377.1511` n `48` status `ready` deltaP `9.9085` edge `31.3632` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.6583` n `48` status `ready` deltaP `3.9671` edge `13.8688` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5659` n `48` status `ready` deltaP `40.7986` edge `1.6745` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.4518` n `48` status `ready` deltaP `33.1597` edge `1.5818` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.6486` n `48` status `ready` deltaP `37.8472` edge `1.4551` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1062` n `39` status `ready` deltaP `45.3259` edge `0.3787` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0233` n `48` status `ready` deltaP `40.625` edge `0.1413` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4243` n `48` status `ready` deltaP `22.9166` edge `0.2123` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.4195` n `48` status `ready` deltaP `11.2296` edge `0.2132` maxDD `-3.5821`
- `market_context_high->fx_4h` score `2.327` n `48` status `ready` deltaP `28.6077` edge `0.0245` maxDD `-0.0372`
- `market_context_high->fx_24h` score `1.9868` n `48` status `ready` deltaP `24.6528` edge `0.0384` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.7621` n `48` status `ready` deltaP `16.0061` edge `0.0624` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.723` n `48` status `ready` deltaP `15.8059` edge `0.0808` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4035` n `39` status `ready` deltaP `19.051` edge `0.0241` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1817` n `39` status `ready` deltaP `19.6725` edge `0.0535` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9498` n `48` status `ready` deltaP `2.3374` edge `0.3717` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.7834` n `39` status `ready` deltaP `14.5052` edge `0.0032` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6353` n `48` status `ready` deltaP `14.8827` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
