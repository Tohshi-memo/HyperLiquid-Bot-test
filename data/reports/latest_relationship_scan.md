# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T20:22:28.218292+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11479`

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

- `risk_on_high->unknown_24h` score `813.2519` n `54` status `ready` deltaP `3.2986` edge `67.749` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `813.2519` n `54` status `ready` deltaP `3.2986` edge `67.749` maxDD `0.0`
- `market_context_high->unknown_24h` score `615.9671` n `230` status `ready` deltaP `3.2986` edge `51.3086` maxDD `0.0`
- `risk_on_high->unknown_4h` score `234.3367` n `54` status `ready` deltaP `3.3537` edge `19.5057` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `234.3367` n `54` status `ready` deltaP `3.3537` edge `19.5057` maxDD `0.0`
- `market_context_high->unknown_4h` score `173.8551` n `230` status `ready` deltaP `-0.1246` edge `14.5056` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `41.2216` n `54` status `ready` deltaP `-10.4347` edge `3.5317` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `41.2216` n `54` status `ready` deltaP `-10.4347` edge `3.5317` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5827` n `230` status `ready` deltaP `-2.7858` edge `3.0108` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `17.7394` n `57` status `ready` deltaP `6.3294` edge `1.4412` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6231` n `54` status `ready` deltaP `66.8402` edge `0.1196` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6231` n `54` status `ready` deltaP `66.8402` edge `0.1196` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `5.7975` n `31` status `ready` deltaP `27.8685` edge `0.3255` maxDD `-1.5868`
- `news_risk_high->crypto_alt_4h` score `4.9376` n `55` status `ready` deltaP `16.9678` edge `0.4293` maxDD `-6.143`
- `macro_risk_high->crypto_major_1h` score `4.8908` n `31` status `ready` deltaP `22.0156` edge `0.2905` maxDD `-1.7099`
- `macro_risk_high->equity_1h` score `1.5934` n `31` status `ready` deltaP `12.2561` edge `0.0723` maxDD `-0.6979`
- `risk_on_high->fx_4h` score `1.5783` n `54` status `ready` deltaP `22.8941` edge `0.015` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5783` n `54` status `ready` deltaP `22.8941` edge `0.015` maxDD `-0.2218`
- `macro_risk_high->metal_1h` score `1.4282` n `31` status `ready` deltaP `17.2107` edge `0.0205` maxDD `-0.2975`
- `news_risk_high->crypto_major_4h` score `1.0775` n `55` status `ready` deltaP `9.8476` edge `0.2758` maxDD `-11.2648`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
