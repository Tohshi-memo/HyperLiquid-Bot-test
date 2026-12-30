# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T13:07:34.982098+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `399.6214` n `54` status `ready` deltaP `0.8681` edge `33.296` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `399.6214` n `54` status `ready` deltaP `0.8681` edge `33.296` maxDD `0.0`
- `news_risk_high->unknown_24h` score `393.7138` n `74` status `ready` deltaP `0.8681` edge `32.8037` maxDD `0.0`
- `market_context_high->unknown_24h` score `365.2906` n `223` status `ready` deltaP `0.8681` edge `30.4351` maxDD `0.0`
- `risk_on_high->unknown_4h` score `96.4476` n `54` status `ready` deltaP `7.4695` edge `7.9875` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.4476` n `54` status `ready` deltaP `7.4695` edge `7.9875` maxDD `0.0`
- `market_context_high->unknown_4h` score `60.0823` n `254` status `ready` deltaP `3.1388` edge `5.0032` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.4471` n `83` status `ready` deltaP `-5.2052` edge `2.9329` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.2254` n `54` status `ready` deltaP `43.2291` edge `0.0772` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.2254` n `54` status `ready` deltaP `43.2291` edge `0.0772` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.7861` n `74` status `ready` deltaP `31.2406` edge `0.065` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7143` n `74` status `ready` deltaP `25.0891` edge `0.2808` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1524` n `54` status `ready` deltaP `18.3209` edge `0.01` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1524` n `54` status `ready` deltaP `18.3209` edge `0.01` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.712` n `83` status `ready` deltaP `14.3329` edge `0.008` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5759` n `83` status `ready` deltaP `12.5153` edge `0.014` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2338` n `83` status `ready` deltaP `8.5726` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1478` n `83` status `ready` deltaP `12.5422` edge `-0.0017` maxDD `-0.7036`
- `news_risk_high->equity_24h` score `0.0356` n `74` status `ready` deltaP `7.7609` edge `0.1829` maxDD `-8.4057`
- `news_risk_high->crypto_major_1h` score `-0.0255` n `83` status `ready` deltaP `3.4828` edge `0.0697` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
