# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T15:37:40.083680+00:00`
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

- `risk_on_high->unknown_24h` score `796.1087` n `54` status `ready` deltaP `3.2986` edge `66.3204` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `796.1087` n `54` status `ready` deltaP `3.2986` edge `66.3204` maxDD `0.0`
- `market_context_high->unknown_24h` score `624.6011` n `242` status `ready` deltaP `3.2986` edge `52.0281` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.7997` n `54` status `ready` deltaP `3.5061` edge `19.6266` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.7997` n `54` status `ready` deltaP `3.5061` edge `19.6266` maxDD `0.0`
- `market_context_high->unknown_4h` score `154.6312` n `242` status `ready` deltaP `-0.2129` edge `12.9042` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `47.8228` n `54` status `ready` deltaP `-10.1353` edge `4.0798` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.8228` n `54` status `ready` deltaP `-10.1353` edge `4.0798` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.0838` n `242` status `ready` deltaP `-1.9474` edge `3.1303` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `34.5753` n `36` status `ready` deltaP `3.5061` edge `2.8579` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.6159` n `54` status `ready` deltaP `66.8402` edge `0.119` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6159` n `54` status `ready` deltaP `66.8402` edge `0.119` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.8065` n `36` status `ready` deltaP `19.9017` edge `0.4191` maxDD `-3.1016`
- `news_risk_high->unknown_1h` score `3.5627` n `48` status `ready` deltaP `6.2999` edge `0.26` maxDD `-0.0755`
- `news_risk_high->commodity_4h` score `1.6706` n `36` status `ready` deltaP `10.5013` edge `0.2344` maxDD `-2.5514`
- `risk_on_high->fx_4h` score `1.6526` n `54` status `ready` deltaP `23.8087` edge `0.0151` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6526` n `54` status `ready` deltaP `23.8087` edge `0.0151` maxDD `-0.2218`
- `news_risk_high->crypto_major_4h` score `1.4376` n `36` status `ready` deltaP `11.8733` edge `0.2148` maxDD `-6.4384`
- `news_risk_high->metal_4h` score `0.5835` n `36` status `ready` deltaP `11.1111` edge `0.0021` maxDD `-0.5375`
- `news_risk_high->commodity_1h` score `0.3156` n `48` status `ready` deltaP `7.2854` edge `0.0475` maxDD `-1.1156`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
