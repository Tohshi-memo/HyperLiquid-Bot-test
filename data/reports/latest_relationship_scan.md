# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T15:22:36.991655+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11534`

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

- `risk_on_high->unknown_24h` score `796.0883` n `54` status `ready` deltaP `3.2986` edge `66.3187` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `796.0883` n `54` status `ready` deltaP `3.2986` edge `66.3187` maxDD `0.0`
- `market_context_high->unknown_24h` score `619.6151` n `243` status `ready` deltaP `3.2986` edge `51.6126` maxDD `0.0`
- `risk_on_high->unknown_4h` score `236.0253` n `54` status `ready` deltaP `3.5061` edge `19.6454` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `236.0253` n `54` status `ready` deltaP `3.5061` edge `19.6454` maxDD `0.0`
- `market_context_high->unknown_4h` score `153.0137` n `243` status `ready` deltaP `-0.1976` edge `12.7693` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `47.9368` n `54` status `ready` deltaP `-10.1353` edge `4.0893` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.9368` n `54` status `ready` deltaP `-10.1353` edge `4.0893` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `39.9429` n `35` status `ready` deltaP `3.5061` edge `3.3052` maxDD `0.0`
- `market_context_high->unknown_1h` score `36.9468` n `243` status `ready` deltaP `-1.9049` edge `3.1186` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.6159` n `54` status `ready` deltaP `66.8402` edge `0.119` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6159` n `54` status `ready` deltaP `66.8402` edge `0.119` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `4.394` n `35` status `ready` deltaP `21.8859` edge `0.4616` maxDD `-1.8674`
- `news_risk_high->unknown_1h` score `2.6315` n `47` status `ready` deltaP `6.2555` edge `0.1827` maxDD `-0.0755`
- `news_risk_high->crypto_major_4h` score `2.1708` n `35` status `ready` deltaP `13.4669` edge `0.2696` maxDD `-4.4859`
- `risk_on_high->fx_4h` score `1.6404` n `54` status `ready` deltaP `23.6563` edge `0.0151` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6404` n `54` status `ready` deltaP `23.6563` edge `0.0151` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.6261` n `35` status `ready` deltaP `9.3902` edge `0.2361` maxDD `-2.5514`
- `news_risk_high->metal_4h` score `0.7639` n `35` status `ready` deltaP `12.8571` edge `0.0055` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `0.6072` n `47` status `ready` deltaP `2.1117` edge `0.129` maxDD `-2.552`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
