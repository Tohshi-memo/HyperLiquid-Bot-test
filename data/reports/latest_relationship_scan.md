# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T21:07:25.719116+00:00`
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

- `risk_on_high->unknown_24h` score `813.7823` n `54` status `ready` deltaP `3.2986` edge `67.7932` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `813.7823` n `54` status `ready` deltaP `3.2986` edge `67.7932` maxDD `0.0`
- `market_context_high->unknown_24h` score `606.4547` n `227` status `ready` deltaP `3.2986` edge `50.5159` maxDD `0.0`
- `risk_on_high->unknown_4h` score `233.2051` n `54` status `ready` deltaP `3.3537` edge `19.4114` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `233.2051` n `54` status `ready` deltaP `3.3537` edge `19.4114` maxDD `0.0`
- `market_context_high->unknown_4h` score `178.985` n `227` status `ready` deltaP `-0.1705` edge `14.9334` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `40.1644` n `54` status `ready` deltaP `-10.5844` edge `3.4446` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `40.1644` n `54` status `ready` deltaP `-10.5844` edge `3.4446` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.3469` n `227` status `ready` deltaP `-2.6386` edge `3.0735` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `16.6823` n `57` status `ready` deltaP `6.1797` edge `1.3541` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6255` n `54` status `ready` deltaP `66.8402` edge `0.1198` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6255` n `54` status `ready` deltaP `66.8402` edge `0.1198` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `5.7603` n `31` status `ready` deltaP `27.5691` edge `0.3244` maxDD `-1.5868`
- `news_risk_high->crypto_alt_4h` score `5.2833` n `57` status `ready` deltaP `17.6589` edge `0.4535` maxDD `-6.143`
- `macro_risk_high->crypto_major_1h` score `4.8332` n `31` status `ready` deltaP `21.5665` edge `0.2887` maxDD `-1.7099`
- `news_risk_high->crypto_major_4h` score `2.1582` n `57` status `ready` deltaP `10.7937` edge `0.3112` maxDD `-11.2648`
- `macro_risk_high->equity_1h` score `1.5958` n `31` status `ready` deltaP `12.2561` edge `0.0725` maxDD `-0.6979`
- `risk_on_high->fx_4h` score `1.5649` n `54` status `ready` deltaP `22.7416` edge `0.0149` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5649` n `54` status `ready` deltaP `22.7416` edge `0.0149` maxDD `-0.2218`
- `macro_risk_high->metal_1h` score `1.4282` n `31` status `ready` deltaP `17.2107` edge `0.0205` maxDD `-0.2975`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
