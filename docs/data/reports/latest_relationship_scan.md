# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T09:52:27.536310+00:00`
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

- `news_risk_high->unknown_24h` score `535.7158` n `56` status `ready` deltaP `0.8681` edge `44.6372` maxDD `0.0`
- `risk_on_high->unknown_24h` score `524.5066` n `54` status `ready` deltaP `0.8681` edge `43.7031` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `524.5066` n `54` status `ready` deltaP `0.8681` edge `43.7031` maxDD `0.0`
- `market_context_high->unknown_24h` score `391.8574` n `235` status `ready` deltaP `0.8681` edge `32.649` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.5676` n `54` status `ready` deltaP `5.6402` edge `14.0097` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.5676` n `54` status `ready` deltaP `5.6402` edge `14.0097` maxDD `0.0`
- `news_risk_high->unknown_4h` score `115.6092` n `56` status `ready` deltaP `5.6402` edge `9.5965` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.1856` n `235` status `ready` deltaP `1.3849` edge `8.2735` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `55.9639` n `56` status `ready` deltaP `-8.116` edge `4.7393` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.0731` n `54` status `ready` deltaP `-6.9916` edge `3.0797` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.0731` n `54` status `ready` deltaP `-6.9916` edge `3.0797` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.2623` n `235` status `ready` deltaP `0.8886` edge `2.4596` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `7.3762` n `56` status `ready` deltaP `40.8482` edge `0.3607` maxDD `-0.4673`
- `risk_on_high->fx_24h` score `6.1797` n `54` status `ready` deltaP `62.1527` edge `0.1139` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1797` n `54` status `ready` deltaP `62.1527` edge `0.1139` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7014` n `56` status `ready` deltaP `34.1022` edge `0.1222` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3505` n `54` status `ready` deltaP `20.3026` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3505` n `54` status `ready` deltaP `20.3026` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->crypto_major_24h` score `1.1835` n `56` status `ready` deltaP `14.261` edge `0.5702` maxDD `-33.0833`
- `news_risk_high->index_1h` score `0.8907` n `56` status `ready` deltaP `12.9384` edge `0.005` maxDD `-0.0289`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
