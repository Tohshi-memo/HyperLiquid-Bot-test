# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T15:07:30.212032+00:00`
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

- `news_risk_high->unknown_24h` score `628.3475` n `52` status `ready` deltaP `3.2986` edge `52.3403` maxDD `0.0`
- `risk_on_high->unknown_24h` score `569.2439` n `54` status `ready` deltaP `3.2986` edge `47.415` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `569.2439` n `54` status `ready` deltaP `3.2986` edge `47.415` maxDD `0.0`
- `market_context_high->unknown_24h` score `436.5947` n `235` status `ready` deltaP `3.2986` edge `36.3609` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.8576` n `54` status `ready` deltaP `5.6402` edge `14.1172` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.8576` n `54` status `ready` deltaP `5.6402` edge `14.1172` maxDD `0.0`
- `news_risk_high->unknown_4h` score `148.7124` n `52` status `ready` deltaP `5.6402` edge `12.3551` maxDD `0.0`
- `market_context_high->unknown_4h` score `88.4267` n `242` status `ready` deltaP `1.508` edge `7.3761` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `50.3043` n `59` status `ready` deltaP `-4.1764` edge `4.2414` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `37.2683` n `54` status `ready` deltaP `-7.4407` edge `3.1823` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `37.2683` n `54` status `ready` deltaP `-7.4407` edge `3.1823` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `25.1436` n `245` status `ready` deltaP `0.4656` edge `2.1192` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.4959` n `52` status `ready` deltaP `46.6614` edge `0.4068` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4295` n `54` status `ready` deltaP `64.9305` edge `0.1162` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4295` n `54` status `ready` deltaP `64.9305` edge `0.1162` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.828` n `52` status `ready` deltaP `33.734` edge `0.1352` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.1259` n `52` status `ready` deltaP `18.6566` edge `0.6957` maxDD `-26.879`
- `risk_on_high->fx_4h` score `1.3323` n `54` status `ready` deltaP `20.1502` edge `0.0128` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3323` n `54` status `ready` deltaP `20.1502` edge `0.0128` maxDD `-0.2218`
- `news_risk_high->index_24h` score `0.5406` n `52` status `ready` deltaP `16.9739` edge `0.0309` maxDD `-1.2543`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
