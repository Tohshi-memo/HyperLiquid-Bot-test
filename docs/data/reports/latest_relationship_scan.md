# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T22:52:26.616195+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11120`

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

- `news_risk_high->unknown_24h` score `694.2421` n `51` status `ready` deltaP `3.6458` edge `57.8292` maxDD `0.0`
- `risk_on_high->unknown_24h` score `644.6761` n `54` status `ready` deltaP `3.6458` edge `53.6987` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `644.6761` n `54` status `ready` deltaP `3.6458` edge `53.6987` maxDD `0.0`
- `market_context_high->unknown_24h` score `512.0269` n `235` status `ready` deltaP `3.6458` edge `42.6446` maxDD `0.0`
- `risk_on_high->unknown_4h` score `218.7468` n `54` status `ready` deltaP `5.6402` edge `18.1913` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `218.7468` n `54` status `ready` deltaP `5.6402` edge `18.1913` maxDD `0.0`
- `news_risk_high->unknown_4h` score `152.1612` n `58` status `ready` deltaP `5.6402` edge `12.6425` maxDD `0.0`
- `market_context_high->unknown_4h` score `131.9259` n `245` status `ready` deltaP `1.5586` edge `11.0007` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `61.286` n `58` status `ready` deltaP `-3.0147` edge `5.1488` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `45.396` n `54` status `ready` deltaP `-7.7401` edge `3.8616` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `45.396` n `54` status `ready` deltaP `-7.7401` edge `3.8616` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `33.2713` n `245` status `ready` deltaP `0.1662` edge `2.7985` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.3557` n `51` status `ready` deltaP `45.8537` edge `0.4005` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4705` n `54` status `ready` deltaP `65.2777` edge `0.1173` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4705` n `54` status `ready` deltaP `65.2777` edge `0.1173` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9837` n `51` status `ready` deltaP `34.4362` edge `0.1435` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.0389` n `51` status `ready` deltaP `16.7382` edge `0.6813` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.3383` n `54` status `ready` deltaP `20.1502` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3383` n `54` status `ready` deltaP `20.1502` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8963` n `58` status `ready` deltaP `13.0446` edge `0.0048` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
