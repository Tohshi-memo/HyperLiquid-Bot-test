# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T14:52:28.616443+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11142`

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

- `news_risk_high->unknown_24h` score `624.9263` n `52` status `ready` deltaP `3.2986` edge `52.0552` maxDD `0.0`
- `risk_on_high->unknown_24h` score `565.8227` n `54` status `ready` deltaP `3.2986` edge `47.1299` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `565.8227` n `54` status `ready` deltaP `3.2986` edge `47.1299` maxDD `0.0`
- `market_context_high->unknown_24h` score `433.1735` n `235` status `ready` deltaP `3.2986` edge `36.0758` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.5132` n `54` status `ready` deltaP `5.6402` edge `14.0885` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.5132` n `54` status `ready` deltaP `5.6402` edge `14.0885` maxDD `0.0`
- `news_risk_high->unknown_4h` score `148.368` n `52` status `ready` deltaP `5.6402` edge `12.3264` maxDD `0.0`
- `market_context_high->unknown_4h` score `89.9121` n `241` status `ready` deltaP `1.4908` edge `7.5` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `50.0355` n `59` status `ready` deltaP `-4.1764` edge `4.219` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.9995` n `54` status `ready` deltaP `-7.4407` edge `3.1599` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.9995` n `54` status `ready` deltaP `-7.4407` edge `3.1599` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.8748` n `245` status `ready` deltaP `0.4656` edge `2.0968` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.47` n `52` status `ready` deltaP `46.4877` edge `0.4058` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4144` n `54` status `ready` deltaP `64.7569` edge `0.1161` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4144` n `54` status `ready` deltaP `64.7569` edge `0.1161` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8045` n `52` status `ready` deltaP `33.5604` edge `0.1344` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.1236` n `52` status `ready` deltaP `18.6566` edge `0.6954` maxDD `-26.879`
- `risk_on_high->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->index_24h` score `0.5394` n `52` status `ready` deltaP `16.9739` edge `0.0308` maxDD `-1.2543`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
