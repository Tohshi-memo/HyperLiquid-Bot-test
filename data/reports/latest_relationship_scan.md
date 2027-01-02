# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T19:52:30.378054+00:00`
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

- `risk_on_high->unknown_24h` score `813.0791` n `54` status `ready` deltaP `3.2986` edge `67.7346` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `813.0791` n `54` status `ready` deltaP `3.2986` edge `67.7346` maxDD `0.0`
- `market_context_high->unknown_24h` score `622.1063` n `232` status `ready` deltaP `3.2986` edge `51.8202` maxDD `0.0`
- `risk_on_high->unknown_4h` score `233.9215` n `54` status `ready` deltaP `3.3537` edge `19.4711` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `233.9215` n `54` status `ready` deltaP `3.3537` edge `19.4711` maxDD `0.0`
- `market_context_high->unknown_4h` score `171.7011` n `232` status `ready` deltaP `-0.0946` edge `14.3259` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `44.2528` n `54` status `ready` deltaP `-10.4347` edge `3.7843` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `44.2528` n `54` status `ready` deltaP `-10.4347` edge `3.7843` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.629` n `232` status `ready` deltaP `-2.6921` edge `3.1807` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `20.7706` n `57` status `ready` deltaP `6.3294` edge `1.6938` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6219` n `54` status `ready` deltaP `66.8402` edge `0.1195` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6219` n `54` status `ready` deltaP `66.8402` edge `0.1195` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `5.7975` n `31` status `ready` deltaP `27.8685` edge `0.3255` maxDD `-1.5868`
- `macro_risk_high->crypto_major_1h` score `4.9111` n `31` status `ready` deltaP `22.1653` edge `0.2912` maxDD `-1.7099`
- `news_risk_high->crypto_alt_4h` score `4.6832` n `53` status `ready` deltaP `16.0377` edge `0.4143` maxDD `-6.143`
- `risk_on_high->fx_4h` score `1.5905` n `54` status `ready` deltaP `23.0465` edge `0.015` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5905` n `54` status `ready` deltaP `23.0465` edge `0.015` maxDD `-0.2218`
- `macro_risk_high->equity_1h` score `1.5874` n `31` status `ready` deltaP `12.2561` edge `0.0718` maxDD `-0.6979`
- `macro_risk_high->metal_1h` score `1.4402` n `31` status `ready` deltaP `17.3604` edge `0.0205` maxDD `-0.2975`
- `news_risk_high->crypto_alt_1h` score `0.9963` n `57` status `ready` deltaP `4.8351` edge `0.1314` maxDD `-3.782`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
