# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T01:22:28.573738+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4227`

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

- `market_context_high->unknown_4h` score `983.3831` n `51` status `ready` deltaP `3.6585` edge `81.9242` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.6134` n `51` status `ready` deltaP `3.7131` edge `19.035` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.2996` n `51` status `ready` deltaP `69.9653` edge `5.2252` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.9546` n `51` status `ready` deltaP `65.2778` edge `4.4777` maxDD `0.0`
- `market_context_high->equity_24h` score `28.132` n `51` status `ready` deltaP `38.1944` edge `2.0897` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4457` n `51` status `ready` deltaP `49.7998` edge `1.7638` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.1589` n `51` status `ready` deltaP `45.2057` edge `1.353` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0043` n `51` status `ready` deltaP `35.6229` edge `0.4574` maxDD `-1.229`
- `market_context_high->index_24h` score `6.1857` n `51` status `ready` deltaP `40.4514` edge `0.2458` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.1002` n `51` status `ready` deltaP `40.5331` edge `0.6042` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `3.4549` n `38` status `ready` deltaP `18.8383` edge `0.5574` maxDD `-14.8704`
- `news_risk_high->fx_4h` score `3.201` n `38` status `ready` deltaP `37.0667` edge `0.0296` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.0603` n `51` status `ready` deltaP `20.8304` edge `0.0605` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9379` n `51` status `ready` deltaP `10.5906` edge `0.2982` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.455` n `51` status `ready` deltaP `7.4322` edge `0.2335` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `0.8779` n `50` status `ready` deltaP `7.6886` edge `0.1897` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `0.4155` n `51` status `ready` deltaP `5.2905` edge `0.0756` maxDD `-1.0997`
- `news_risk_high->crypto_alt_1h` score `0.3335` n `50` status `ready` deltaP `-1.509` edge `0.1658` maxDD `-6.039`
- `market_context_high->fx_1h` score `0.3251` n `51` status `ready` deltaP `8.1807` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->crypto_major_4h` score `0.2873` n `38` status `ready` deltaP `6.9721` edge `0.2609` maxDD `-17.6435`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
