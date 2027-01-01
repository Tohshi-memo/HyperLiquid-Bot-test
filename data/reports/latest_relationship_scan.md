# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T11:07:34.668067+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10850`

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

- `news_risk_high->unknown_24h` score `618.8306` n `53` status `ready` deltaP `1.5625` edge `51.5588` maxDD `0.0`
- `risk_on_high->unknown_24h` score `531.6158` n `54` status `ready` deltaP `1.5625` edge `44.2909` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `531.6158` n `54` status `ready` deltaP `1.5625` edge `44.2909` maxDD `0.0`
- `market_context_high->unknown_24h` score `398.9666` n `235` status `ready` deltaP `1.5625` edge `33.2368` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.068` n `54` status `ready` deltaP `5.6402` edge `14.0514` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.068` n `54` status `ready` deltaP `5.6402` edge `14.0514` maxDD `0.0`
- `news_risk_high->unknown_4h` score `138.6816` n `53` status `ready` deltaP `5.6402` edge `11.5192` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.686` n `235` status `ready` deltaP `1.3849` edge `8.3152` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `65.0883` n `53` status `ready` deltaP `-7.341` edge `5.4945` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.0611` n `54` status `ready` deltaP `-6.9916` edge `3.0787` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.0611` n `54` status `ready` deltaP `-6.9916` edge `3.0787` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `27.5366` n `238` status `ready` deltaP `0.6025` edge `2.3177` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2684` n `53` status `ready` deltaP `45.9021` edge `0.3929` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.202` n `54` status `ready` deltaP `62.3263` edge `0.1146` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.202` n `54` status `ready` deltaP `62.3263` edge `0.1146` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7282` n `53` status `ready` deltaP `33.1925` edge `0.1305` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.903` n `53` status `ready` deltaP `17.4955` edge `0.6858` maxDD `-27.4201`
- `risk_on_high->fx_4h` score `1.3347` n `54` status `ready` deltaP `20.1502` edge `0.013` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3347` n `54` status `ready` deltaP `20.1502` edge `0.013` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.763` n `53` status `ready` deltaP `15.888` edge `0.0155` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
