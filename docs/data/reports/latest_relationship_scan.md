# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T09:07:28.374373+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10952`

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

- `risk_on_high->unknown_24h` score `745.6482` n `54` status `ready` deltaP `3.4722` edge `62.1142` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `745.6482` n `54` status `ready` deltaP `3.4722` edge `62.1142` maxDD `0.0`
- `market_context_high->unknown_24h` score `612.999` n `235` status `ready` deltaP `3.4722` edge `51.0601` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.0831` n `54` status `ready` deltaP `4.2683` edge `19.8118` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.0831` n `54` status `ready` deltaP `4.2683` edge `19.8118` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.2622` n `245` status `ready` deltaP `0.1867` edge `12.6212` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `78.9643` n `31` status `ready` deltaP `4.2683` edge `6.5519` maxDD `0.0`
- `risk_on_high->unknown_1h` score `51.4706` n `54` status `ready` deltaP `-9.0874` edge `4.3768` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `51.4706` n `54` status `ready` deltaP `-9.0874` edge `4.3768` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `39.3459` n `245` status `ready` deltaP `-1.1811` edge `3.3137` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `24.9708` n `41` status `ready` deltaP `-0.325` edge `2.1046` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `9.2778` n `31` status `ready` deltaP `31.4074` edge `0.5848` maxDD `-0.6828`
- `news_risk_high->crypto_major_4h` score `8.21` n `31` status `ready` deltaP `30.3403` edge `0.5079` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->equity_4h` score `3.1562` n `31` status `ready` deltaP `21.4496` edge `0.1567` maxDD `-0.6008`
- `news_risk_high->metal_4h` score `2.7002` n `31` status `ready` deltaP `36.0297` edge `0.0082` maxDD `-0.5375`
- `news_risk_high->crypto_major_1h` score `1.7009` n `41` status `ready` deltaP `5.3052` edge `0.1618` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
