# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T14:37:44.855413+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11154`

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

- `news_risk_high->unknown_24h` score `621.4828` n `52` status `ready` deltaP `3.125` edge `51.7694` maxDD `0.0`
- `risk_on_high->unknown_24h` score `562.3792` n `54` status `ready` deltaP `3.125` edge `46.8441` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `562.3792` n `54` status `ready` deltaP `3.125` edge `46.8441` maxDD `0.0`
- `market_context_high->unknown_24h` score `429.73` n `235` status `ready` deltaP `3.125` edge `35.79` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.4868` n `54` status `ready` deltaP `5.6402` edge `14.0863` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.4868` n `54` status `ready` deltaP `5.6402` edge `14.0863` maxDD `0.0`
- `news_risk_high->unknown_4h` score `148.3416` n `52` status `ready` deltaP `5.6402` edge `12.3242` maxDD `0.0`
- `market_context_high->unknown_4h` score `91.7647` n `240` status `ready` deltaP `1.4735` edge `7.6545` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `49.7703` n `59` status `ready` deltaP `-4.1764` edge `4.1969` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.7343` n `54` status `ready` deltaP `-7.4407` edge `3.1378` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.7343` n `54` status `ready` deltaP `-7.4407` edge `3.1378` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.6096` n `245` status `ready` deltaP `0.4656` edge `2.0747` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.4525` n `52` status `ready` deltaP `46.3141` edge `0.4055` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.3993` n `54` status `ready` deltaP `64.5833` edge `0.116` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.3993` n `54` status `ready` deltaP `64.5833` edge `0.116` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7834` n `52` status `ready` deltaP `33.3867` edge `0.1338` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.122` n `52` status `ready` deltaP `18.6566` edge `0.6952` maxDD `-26.879`
- `risk_on_high->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->index_24h` score `0.5382` n `52` status `ready` deltaP `16.9739` edge `0.0307` maxDD `-1.2543`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
