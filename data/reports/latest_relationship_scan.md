# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T17:22:27.502869+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11550`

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

- `risk_on_high->unknown_24h` score `811.4951` n `54` status `ready` deltaP `3.2986` edge `67.6026` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `811.4951` n `54` status `ready` deltaP `3.2986` edge `67.6026` maxDD `0.0`
- `market_context_high->unknown_24h` score `633.3707` n `236` status `ready` deltaP `3.2986` edge `52.7589` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.2763` n `54` status `ready` deltaP `3.3537` edge `19.584` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.2763` n `54` status `ready` deltaP `3.3537` edge `19.584` maxDD `0.0`
- `market_context_high->unknown_4h` score `165.3878` n `236` status `ready` deltaP `-0.0361` edge `13.7994` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `45.814` n `54` status `ready` deltaP `-10.285` edge `3.9134` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `45.814` n `54` status `ready` deltaP `-10.285` edge `3.9134` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.5296` n `236` status `ready` deltaP `-2.3597` edge `3.1702` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `17.0647` n `55` status `ready` deltaP `6.4153` edge `1.3844` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6183` n `54` status `ready` deltaP `66.8402` edge `0.1192` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6183` n `54` status `ready` deltaP `66.8402` edge `0.1192` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `1.8161` n `43` status `ready` deltaP `9.359` edge `0.3014` maxDD `-6.143`
- `risk_on_high->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.575` n `43` status `ready` deltaP `5.9664` edge `0.1817` maxDD `-2.5514`
- `news_risk_high->crypto_alt_1h` score `0.332` n `55` status `ready` deltaP `3.1764` edge `0.102` maxDD `-3.782`
- `news_risk_high->crypto_major_1h` score `0.1641` n `55` status `ready` deltaP `5.8928` edge `0.0844` maxDD `-5.8783`
- `risk_on_high->fx_1h` score `0.1071` n `54` status `ready` deltaP `8.6438` edge `0.0035` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.1071` n `54` status `ready` deltaP `8.6438` edge `0.0035` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
