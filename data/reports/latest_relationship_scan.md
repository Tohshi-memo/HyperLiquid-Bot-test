# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T14:07:41.458787+00:00`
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

- `news_risk_high->unknown_24h` score `644.2197` n `53` status `ready` deltaP `2.9514` edge `53.6653` maxDD `0.0`
- `risk_on_high->unknown_24h` score `557.0049` n `54` status `ready` deltaP `2.9514` edge `46.3974` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `557.0049` n `54` status `ready` deltaP `2.9514` edge `46.3974` maxDD `0.0`
- `market_context_high->unknown_24h` score `424.3557` n `235` status `ready` deltaP `2.9514` edge `35.3433` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.4208` n `54` status `ready` deltaP `5.6402` edge `14.0808` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.4208` n `54` status `ready` deltaP `5.6402` edge `14.0808` maxDD `0.0`
- `news_risk_high->unknown_4h` score `139.0344` n `53` status `ready` deltaP `5.6402` edge `11.5486` maxDD `0.0`
- `market_context_high->unknown_4h` score `95.5299` n `238` status `ready` deltaP `1.4385` edge `7.9685` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `51.4245` n `58` status `ready` deltaP `-6.0139` edge `4.347` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.8315` n `54` status `ready` deltaP `-7.291` edge `3.1449` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.8315` n `54` status `ready` deltaP `-7.291` edge `3.1449` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.7068` n `245` status `ready` deltaP `0.6153` edge `2.0818` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.3435` n `53` status `ready` deltaP `46.0757` edge `0.398` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.383` n `54` status `ready` deltaP `64.4097` edge `0.1158` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.383` n `54` status `ready` deltaP `64.4097` edge `0.1158` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7205` n `53` status `ready` deltaP `33.3661` edge `0.1287` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.8032` n `53` status `ready` deltaP `17.4955` edge `0.673` maxDD `-27.4201`
- `risk_on_high->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.509` n `58` status `ready` deltaP `11.6973` edge `0.0043` maxDD `-0.0289`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
