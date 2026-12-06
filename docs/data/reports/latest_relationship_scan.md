# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T00:22:23.358373+00:00`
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

- `market_context_high->unknown_4h` score `993.3755` n `51` status `ready` deltaP `3.6585` edge `82.7569` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.9914` n `51` status `ready` deltaP `3.7131` edge `19.0665` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.0305` n `51` status `ready` deltaP `69.2708` edge `5.2074` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.0506` n `51` status `ready` deltaP `65.2778` edge `4.4857` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0228` n `51` status `ready` deltaP `38.1944` edge `2.0806` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4999` n `51` status `ready` deltaP `49.9522` edge `1.7673` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.2491` n `51` status `ready` deltaP `45.3581` edge `1.3595` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.9717` n `51` status `ready` deltaP `35.4705` edge `0.4557` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1534` n `51` status `ready` deltaP `41.2275` edge `0.6064` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.1086` n `51` status `ready` deltaP `39.7569` edge `0.244` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.2651` n `34` status `ready` deltaP `37.6883` edge `0.0308` maxDD `-0.1304`
- `news_risk_high->crypto_alt_4h` score `2.5227` n `34` status `ready` deltaP `14.9659` edge `0.4637` maxDD `-14.8704`
- `news_risk_high->unknown_1h` score `2.0047` n `46` status `ready` deltaP `-3.2349` edge `0.204` maxDD `-0.5632`
- `market_context_high->index_4h` score `2.0007` n `51` status `ready` deltaP `20.2206` edge `0.0596` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9722` n `51` status `ready` deltaP `10.7403` edge `0.3016` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4621` n `51` status `ready` deltaP `7.4322` edge `0.2344` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.4593` n `51` status `ready` deltaP `5.7478` edge `0.0762` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3251` n `51` status `ready` deltaP `8.1807` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->crypto_major_1h` score `0.2904` n `46` status `ready` deltaP `3.6644` edge `0.1412` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `0.1186` n `46` status `ready` deltaP `-4.2047` edge `0.1509` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
