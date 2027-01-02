# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T09:37:29.320811+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11118`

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

- `risk_on_high->unknown_24h` score `752.0862` n `54` status `ready` deltaP `3.4722` edge `62.6507` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `752.0862` n `54` status `ready` deltaP `3.4722` edge `62.6507` maxDD `0.0`
- `market_context_high->unknown_24h` score `614.0466` n `236` status `ready` deltaP `3.4722` edge `51.1474` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.3831` n `54` status `ready` deltaP `4.2683` edge `19.8368` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.3831` n `54` status `ready` deltaP `4.2683` edge `19.8368` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.5622` n `245` status `ready` deltaP `0.1867` edge `12.6462` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `84.1975` n `30` status `ready` deltaP `4.2683` edge `6.988` maxDD `0.0`
- `risk_on_high->unknown_1h` score `51.6266` n `54` status `ready` deltaP `-9.2371` edge `4.3908` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `51.6266` n `54` status `ready` deltaP `-9.2371` edge `4.3908` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `39.5019` n `245` status `ready` deltaP `-1.3308` edge `3.3277` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `28.2883` n `39` status `ready` deltaP `1.5891` edge `2.3683` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `10.3742` n `30` status `ready` deltaP `37.2765` edge `0.622` maxDD `-0.1464`
- `news_risk_high->crypto_major_4h` score `8.3302` n `30` status `ready` deltaP `29.8476` edge `0.5212` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->equity_4h` score `2.5232` n `30` status `ready` deltaP `17.561` edge `0.1411` maxDD `-1.1662`
- `news_risk_high->metal_4h` score `1.7492` n `30` status `ready` deltaP `35.7521` edge `0.0093` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4089` n `54` status `ready` deltaP `20.9124` edge `0.0141` maxDD `-0.2218`
- `news_risk_high->crypto_major_1h` score `1.1848` n `39` status `ready` deltaP `5.3432` edge `0.1717` maxDD `-2.101`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
