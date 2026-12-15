# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T19:22:30.667227+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8637`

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

- `news_risk_high->unknown_4h` score `742.1145` n `39` status `ready` deltaP `2.3687` edge `61.8343` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `718.4579` n `48` status `ready` deltaP `4.5139` edge `59.8414` maxDD `0.0`
- `market_context_high->unknown_4h` score `377.5809` n `48` status `ready` deltaP `10.061` edge `31.398` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.5983` n `48` status `ready` deltaP `3.8174` edge `13.8648` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5527` n `48` status `ready` deltaP `40.7986` edge `1.6734` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.362` n `48` status `ready` deltaP `32.8125` edge `1.5726` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.5799` n `48` status `ready` deltaP `37.5` edge `1.4486` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1023` n `39` status `ready` deltaP `45.3259` edge `0.3782` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0095` n `48` status `ready` deltaP `40.4514` edge `0.1407` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.4882` n `48` status `ready` deltaP `11.5345` edge `0.2169` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.461` n `48` status `ready` deltaP `23.2639` edge `0.2147` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3416` n `48` status `ready` deltaP `28.7601` edge `0.0247` maxDD `-0.0372`
- `market_context_high->fx_24h` score `1.9952` n `48` status `ready` deltaP `24.6528` edge `0.0391` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.7961` n `48` status `ready` deltaP `16.311` edge `0.0632` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7565` n `48` status `ready` deltaP `15.9556` edge `0.0826` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4375` n `39` status `ready` deltaP `19.3559` edge `0.0249` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1802` n `39` status `ready` deltaP `19.6725` edge `0.0533` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `1.0093` n `48` status `ready` deltaP `2.6423` edge `0.3773` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.798` n `39` status `ready` deltaP `14.6576` edge `0.0034` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6197` n `48` status `ready` deltaP `14.5833` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
