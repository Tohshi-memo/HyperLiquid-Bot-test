# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T20:37:32.709360+00:00`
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

- `risk_on_high->unknown_24h` score `813.3935` n `54` status `ready` deltaP `3.2986` edge `67.7608` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `813.3935` n `54` status `ready` deltaP `3.2986` edge `67.7608` maxDD `0.0`
- `market_context_high->unknown_24h` score `612.7931` n `229` status `ready` deltaP `3.2986` edge `51.0441` maxDD `0.0`
- `risk_on_high->unknown_4h` score `233.8183` n `54` status `ready` deltaP `3.3537` edge `19.4625` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `233.8183` n `54` status `ready` deltaP `3.3537` edge `19.4625` maxDD `0.0`
- `market_context_high->unknown_4h` score `175.4223` n `229` status `ready` deltaP `-0.1397` edge `14.6363` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `40.7272` n `54` status `ready` deltaP `-10.4347` edge `3.4905` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `40.7272` n `54` status `ready` deltaP `-10.4347` edge `3.4905` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.6449` n `229` status `ready` deltaP `-2.8332` edge `3.0163` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `17.245` n `57` status `ready` deltaP `6.3294` edge `1.4` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6243` n `54` status `ready` deltaP `66.8402` edge `0.1197` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6243` n `54` status `ready` deltaP `66.8402` edge `0.1197` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `5.7975` n `31` status `ready` deltaP `27.8685` edge `0.3255` maxDD `-1.5868`
- `news_risk_high->crypto_alt_4h` score `5.1041` n `56` status `ready` deltaP `17.3998` edge `0.4403` maxDD `-6.143`
- `macro_risk_high->crypto_major_1h` score `4.874` n `31` status `ready` deltaP `21.8659` edge `0.2901` maxDD `-1.7099`
- `news_risk_high->crypto_major_4h` score `1.9006` n `56` status `ready` deltaP `10.4094` edge `0.2923` maxDD `-11.2648`
- `macro_risk_high->equity_1h` score `1.5958` n `31` status `ready` deltaP `12.2561` edge `0.0725` maxDD `-0.6979`
- `risk_on_high->fx_4h` score `1.5783` n `54` status `ready` deltaP `22.8941` edge `0.015` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5783` n `54` status `ready` deltaP `22.8941` edge `0.015` maxDD `-0.2218`
- `macro_risk_high->metal_1h` score `1.4282` n `31` status `ready` deltaP `17.2107` edge `0.0205` maxDD `-0.2975`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
