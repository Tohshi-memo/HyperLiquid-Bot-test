# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T07:52:26.134473+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11382`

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

- `news_risk_high->unknown_24h` score `530.8257` n `64` status `ready` deltaP `0.5208` edge `44.232` maxDD `0.0`
- `risk_on_high->unknown_24h` score `503.0085` n `54` status `ready` deltaP `0.5208` edge `41.9139` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `503.0085` n `54` status `ready` deltaP `0.5208` edge `41.9139` maxDD `0.0`
- `market_context_high->unknown_24h` score `370.3593` n `235` status `ready` deltaP `0.5208` edge `30.8598` maxDD `0.0`
- `risk_on_high->unknown_4h` score `174.2508` n `54` status `ready` deltaP `5.6402` edge `14.4833` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `174.2508` n `54` status `ready` deltaP `5.6402` edge `14.4833` maxDD `0.0`
- `market_context_high->unknown_4h` score `104.8688` n `235` status `ready` deltaP `1.3849` edge `8.7471` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `66.8225` n `64` status `ready` deltaP `2.5152` edge `5.5682` maxDD `-0.6475`
- `news_risk_high->unknown_1h` score `42.4316` n `64` status `ready` deltaP `-10.0487` edge `3.6255` maxDD `-0.8035`
- `risk_on_high->unknown_1h` score `35.917` n `54` status `ready` deltaP `-6.6922` edge `3.0647` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `35.917` n `54` status `ready` deltaP `-6.6922` edge `3.0647` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.1062` n `235` status `ready` deltaP `1.188` edge `2.4446` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `4.9203` n `64` status `ready` deltaP `29.6875` edge `0.2861` maxDD `-2.2526`
- `news_risk_high->metal_24h` score `3.6041` n `64` status `ready` deltaP `36.1111` edge `0.1007` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8612` n `64` status `ready` deltaP `18.1512` edge `0.013` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.4872` n `64` status `ready` deltaP `3.7893` edge `0.1139` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
