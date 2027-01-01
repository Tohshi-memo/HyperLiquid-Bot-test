# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T07:37:27.379529+00:00`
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

- `news_risk_high->unknown_24h` score `509.8617` n `65` status `ready` deltaP `0.5208` edge `42.485` maxDD `0.0`
- `risk_on_high->unknown_24h` score `502.9665` n `54` status `ready` deltaP `0.5208` edge `41.9104` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `502.9665` n `54` status `ready` deltaP `0.5208` edge `41.9104` maxDD `0.0`
- `market_context_high->unknown_24h` score `370.3173` n `235` status `ready` deltaP `0.5208` edge `30.8563` maxDD `0.0`
- `risk_on_high->unknown_4h` score `174.0696` n `54` status `ready` deltaP `5.6402` edge `14.4682` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `174.0696` n `54` status `ready` deltaP `5.6402` edge `14.4682` maxDD `0.0`
- `market_context_high->unknown_4h` score `104.6876` n `235` status `ready` deltaP `1.3849` edge `8.732` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `63.3259` n `65` status `ready` deltaP `2.5633` edge `5.2765` maxDD `-0.6475`
- `news_risk_high->unknown_1h` score `43.3501` n `65` status `ready` deltaP `-9.7122` edge `3.6998` maxDD `-0.8035`
- `risk_on_high->unknown_1h` score `35.6482` n `54` status `ready` deltaP `-6.6922` edge `3.0423` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `35.6482` n `54` status `ready` deltaP `-6.6922` edge `3.0423` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `28.8374` n `235` status `ready` deltaP `1.188` edge `2.4222` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `4.6138` n `65` status `ready` deltaP `28.4856` edge `0.2767` maxDD `-2.5698`
- `news_risk_high->metal_24h` score `3.5962` n `65` status `ready` deltaP `36.3274` edge `0.0986` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8784` n `65` status `ready` deltaP `18.4823` edge `0.013` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.5838` n `65` status `ready` deltaP `4.3367` edge `0.1183` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
