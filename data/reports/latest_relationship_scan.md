# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T21:36:17.584320+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11439`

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

- `risk_on_high->unknown_24h` score `814.3067` n `54` status `ready` deltaP `3.2986` edge `67.8369` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `814.3067` n `54` status `ready` deltaP `3.2986` edge `67.8369` maxDD `0.0`
- `market_context_high->unknown_24h` score `599.9795` n `225` status `ready` deltaP `3.2986` edge `49.9763` maxDD `0.0`
- `risk_on_high->unknown_4h` score `233.1845` n `54` status `ready` deltaP `3.2012` edge `19.4107` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `233.1845` n `54` status `ready` deltaP `3.2012` edge `19.4107` maxDD `0.0`
- `market_context_high->unknown_4h` score `183.3127` n `225` status `ready` deltaP `0.0901` edge `15.2923` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `40.1752` n `54` status `ready` deltaP `-10.4347` edge `3.4445` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `40.1752` n `54` status `ready` deltaP `-10.4347` edge `3.4445` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.4854` n `225` status `ready` deltaP `-2.5829` edge `3.168` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `16.693` n `57` status `ready` deltaP `6.3294` edge `1.354` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6279` n `54` status `ready` deltaP `66.8402` edge `0.12` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6279` n `54` status `ready` deltaP `66.8402` edge `0.12` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `5.3808` n `32` status `ready` deltaP `25.1497` edge `0.3089` maxDD `-1.5868`
- `news_risk_high->crypto_alt_4h` score `5.2385` n `57` status `ready` deltaP `17.354` edge `0.4518` maxDD `-6.143`
- `macro_risk_high->crypto_major_1h` score `4.507` n `32` status `ready` deltaP `19.1991` edge `0.2773` maxDD `-1.7099`
- `news_risk_high->crypto_major_4h` score `2.105` n `57` status `ready` deltaP `10.4889` edge `0.3088` maxDD `-11.2648`
- `risk_on_high->fx_4h` score `1.5649` n `54` status `ready` deltaP `22.7416` edge `0.0149` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5649` n `54` status `ready` deltaP `22.7416` edge `0.0149` maxDD `-0.2218`
- `macro_risk_high->metal_1h` score `1.4858` n `32` status `ready` deltaP `18.0202` edge `0.0199` maxDD `-0.2975`
- `macro_risk_high->equity_1h` score `1.4015` n `32` status `ready` deltaP `10.2919` edge `0.0694` maxDD `-0.6979`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
