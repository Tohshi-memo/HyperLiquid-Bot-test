# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T10:07:27.196917+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10698`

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

- `news_risk_high->unknown_24h` score `535.9013` n `56` status `ready` deltaP `1.0417` edge `44.6515` maxDD `0.0`
- `risk_on_high->unknown_24h` score `524.6921` n `54` status `ready` deltaP `1.0417` edge `43.7174` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `524.6921` n `54` status `ready` deltaP `1.0417` edge `43.7174` maxDD `0.0`
- `market_context_high->unknown_24h` score `392.0429` n `235` status `ready` deltaP `1.0417` edge `32.6633` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.7392` n `54` status `ready` deltaP `5.6402` edge `14.024` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.7392` n `54` status `ready` deltaP `5.6402` edge `14.024` maxDD `0.0`
- `news_risk_high->unknown_4h` score `115.7808` n `56` status `ready` deltaP `5.6402` edge `9.6108` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.3572` n `235` status `ready` deltaP `1.3849` edge `8.2878` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `55.9495` n `56` status `ready` deltaP `-8.116` edge `4.7381` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.0587` n `54` status `ready` deltaP `-6.9916` edge `3.0785` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.0587` n `54` status `ready` deltaP `-6.9916` edge `3.0785` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.2479` n `235` status `ready` deltaP `0.8886` edge `2.4584` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `7.3882` n `56` status `ready` deltaP `40.8482` edge `0.3617` maxDD `-0.4673`
- `risk_on_high->fx_24h` score `6.1821` n `54` status `ready` deltaP `62.1527` edge `0.1141` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1821` n `54` status `ready` deltaP `62.1527` edge `0.1141` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7002` n `56` status `ready` deltaP `34.1022` edge `0.1221` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3493` n `54` status `ready` deltaP `20.3026` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3493` n `54` status `ready` deltaP `20.3026` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->crypto_major_24h` score `1.1749` n `56` status `ready` deltaP `14.261` edge `0.5691` maxDD `-33.0833`
- `news_risk_high->index_1h` score `0.8788` n `56` status `ready` deltaP `12.7887` edge `0.005` maxDD `-0.0289`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
