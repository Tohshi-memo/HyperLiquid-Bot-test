# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T17:37:30.872560+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11284`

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

- `news_risk_high->unknown_24h` score `644.5415` n `51` status `ready` deltaP `3.2986` edge `53.6898` maxDD `0.0`
- `risk_on_high->unknown_24h` score `594.9755` n `54` status `ready` deltaP `3.2986` edge `49.5593` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `594.9755` n `54` status `ready` deltaP `3.2986` edge `49.5593` maxDD `0.0`
- `market_context_high->unknown_24h` score `462.3263` n `235` status `ready` deltaP `3.2986` edge `38.5052` maxDD `0.0`
- `risk_on_high->unknown_4h` score `171.474` n `54` status `ready` deltaP `5.6402` edge `14.2519` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `171.474` n `54` status `ready` deltaP `5.6402` edge `14.2519` maxDD `0.0`
- `news_risk_high->unknown_4h` score `104.8884` n `58` status `ready` deltaP `5.6402` edge `8.7031` maxDD `0.0`
- `market_context_high->unknown_4h` score `84.6531` n `245` status `ready` deltaP `1.5586` edge `7.0613` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `52.862` n `58` status `ready` deltaP `-2.865` edge `4.4458` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.972` n `54` status `ready` deltaP `-7.5904` edge `3.1586` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.972` n `54` status `ready` deltaP `-7.5904` edge `3.1586` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.8473` n `245` status `ready` deltaP `0.3159` edge `2.0955` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.4977` n `51` status `ready` deltaP `46.5482` edge `0.4077` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4621` n `54` status `ready` deltaP `65.2777` edge `0.1166` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4621` n `54` status `ready` deltaP `65.2777` edge `0.1166` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9561` n `51` status `ready` deltaP `34.4362` edge `0.1412` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.2978` n `51` status `ready` deltaP `18.8215` edge `0.7006` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2568` n `54` status `ready` deltaP `19.2355` edge `0.0126` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2568` n `54` status `ready` deltaP `19.2355` edge `0.0126` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.7957` n `58` status `ready` deltaP `11.847` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
