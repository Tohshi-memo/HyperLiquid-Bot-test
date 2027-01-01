# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T14:22:32.955008+00:00`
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

- `news_risk_high->unknown_24h` score `621.286` n `52` status `ready` deltaP `3.125` edge `51.753` maxDD `0.0`
- `risk_on_high->unknown_24h` score `562.1824` n `54` status `ready` deltaP `3.125` edge `46.8277` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `562.1824` n `54` status `ready` deltaP `3.125` edge `46.8277` maxDD `0.0`
- `market_context_high->unknown_24h` score `429.5332` n `235` status `ready` deltaP `3.125` edge `35.7736` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.464` n `54` status `ready` deltaP `5.6402` edge `14.0844` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.464` n `54` status `ready` deltaP `5.6402` edge `14.0844` maxDD `0.0`
- `news_risk_high->unknown_4h` score `148.3188` n `52` status `ready` deltaP `5.6402` edge `12.3223` maxDD `0.0`
- `market_context_high->unknown_4h` score `93.6257` n `239` status `ready` deltaP `1.4561` edge `7.8097` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `51.8216` n `58` status `ready` deltaP `-4.4394` edge `4.3696` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.7931` n `54` status `ready` deltaP `-7.4407` edge `3.1427` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.7931` n `54` status `ready` deltaP `-7.4407` edge `3.1427` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.6684` n `245` status `ready` deltaP `0.4656` edge `2.0796` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.4243` n `52` status `ready` deltaP `46.1405` edge `0.4043` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.3981` n `54` status `ready` deltaP `64.5833` edge `0.1159` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.3981` n `54` status `ready` deltaP `64.5833` edge `0.1159` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7611` n `52` status `ready` deltaP `33.2131` edge `0.1331` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.1033` n `52` status `ready` deltaP `18.6566` edge `0.6928` maxDD `-26.879`
- `risk_on_high->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->index_24h` score `0.5358` n `52` status `ready` deltaP `16.9739` edge `0.0305` maxDD `-1.2543`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
