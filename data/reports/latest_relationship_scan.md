# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T15:22:27.774651+00:00`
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

- `news_risk_high->unknown_24h` score `622.2275` n `51` status `ready` deltaP `3.2986` edge `51.8303` maxDD `0.0`
- `risk_on_high->unknown_24h` score `572.6615` n `54` status `ready` deltaP `3.2986` edge `47.6998` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `572.6615` n `54` status `ready` deltaP `3.2986` edge `47.6998` maxDD `0.0`
- `market_context_high->unknown_24h` score `440.0123` n `235` status `ready` deltaP `3.2986` edge `36.6457` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.884` n `54` status `ready` deltaP `5.6402` edge `14.1194` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.884` n `54` status `ready` deltaP `5.6402` edge `14.1194` maxDD `0.0`
- `news_risk_high->unknown_4h` score `158.5092` n `51` status `ready` deltaP `5.6402` edge `13.1715` maxDD `0.0`
- `market_context_high->unknown_4h` score `86.5776` n `243` status `ready` deltaP `1.525` edge `7.2219` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.1236` n `58` status `ready` deltaP `-2.865` edge `4.4676` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `37.2336` n `54` status `ready` deltaP `-7.5904` edge `3.1804` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `37.2336` n `54` status `ready` deltaP `-7.5904` edge `3.1804` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `25.1089` n `245` status `ready` deltaP `0.3159` edge `2.1173` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.5656` n `51` status `ready` deltaP `46.7218` edge `0.4122` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4295` n `54` status `ready` deltaP `64.9305` edge `0.1162` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4295` n `54` status `ready` deltaP `64.9305` edge `0.1162` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8663` n `51` status `ready` deltaP `33.5682` edge `0.1395` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.522` n `51` status `ready` deltaP `19.8632` edge `0.7224` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.7838` n `58` status `ready` deltaP `11.6973` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
