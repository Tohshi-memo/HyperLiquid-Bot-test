# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T21:22:47.865681+00:00`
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

- `risk_on_high->unknown_24h` score `814.0355` n `54` status `ready` deltaP `3.2986` edge `67.8143` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `814.0355` n `54` status `ready` deltaP `3.2986` edge `67.8143` maxDD `0.0`
- `market_context_high->unknown_24h` score `603.2567` n `226` status `ready` deltaP `3.2986` edge `50.2494` maxDD `0.0`
- `risk_on_high->unknown_4h` score `233.1761` n `54` status `ready` deltaP `3.2012` edge `19.41` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `233.1761` n `54` status `ready` deltaP `3.2012` edge `19.41` maxDD `0.0`
- `market_context_high->unknown_4h` score `181.1586` n `226` status `ready` deltaP `0.1039` edge `15.1127` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `40.132` n `54` status `ready` deltaP `-10.5844` edge `3.4419` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `40.132` n `54` status `ready` deltaP `-10.5844` edge `3.4419` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.8988` n `226` status `ready` deltaP `-2.6854` edge `3.1198` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `16.6499` n `57` status `ready` deltaP `6.1797` edge `1.3514` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6267` n `54` status `ready` deltaP `66.8402` edge `0.1199` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6267` n `54` status `ready` deltaP `66.8402` edge `0.1199` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `5.7519` n `31` status `ready` deltaP `27.5691` edge `0.3237` maxDD `-1.5868`
- `news_risk_high->crypto_alt_4h` score `5.2591` n `57` status `ready` deltaP `17.5065` edge `0.4525` maxDD `-6.143`
- `macro_risk_high->crypto_major_1h` score `4.8093` n `31` status `ready` deltaP `21.4168` edge `0.2877` maxDD `-1.7099`
- `news_risk_high->crypto_major_4h` score `2.1304` n `57` status `ready` deltaP `10.6413` edge `0.3099` maxDD `-11.2648`
- `macro_risk_high->equity_1h` score `1.5826` n `31` status `ready` deltaP `12.1064` edge `0.0724` maxDD `-0.6979`
- `risk_on_high->fx_4h` score `1.5649` n `54` status `ready` deltaP `22.7416` edge `0.0149` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5649` n `54` status `ready` deltaP `22.7416` edge `0.0149` maxDD `-0.2218`
- `macro_risk_high->metal_1h` score `1.4163` n `31` status `ready` deltaP `17.061` edge `0.0205` maxDD `-0.2975`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
