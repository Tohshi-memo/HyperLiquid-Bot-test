# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T11:22:53.166908+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13099`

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

- `risk_on_high->unknown_24h` score `396.2482` n `54` status `ready` deltaP `0.8681` edge `33.0149` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `396.2482` n `54` status `ready` deltaP `0.8681` edge `33.0149` maxDD `0.0`
- `news_risk_high->unknown_24h` score `390.3406` n `74` status `ready` deltaP `0.8681` edge `32.5226` maxDD `0.0`
- `market_context_high->unknown_24h` score `387.0262` n `219` status `ready` deltaP `0.8681` edge `32.2464` maxDD `0.0`
- `risk_on_high->unknown_4h` score `87.2484` n `54` status `ready` deltaP `7.4695` edge `7.2209` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `87.2484` n `54` status `ready` deltaP `7.4695` edge `7.2209` maxDD `0.0`
- `market_context_high->unknown_4h` score `50.8831` n `254` status `ready` deltaP `3.1388` edge `4.2366` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.5755` n `83` status `ready` deltaP `-4.9058` edge `2.9416` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.1676` n `54` status `ready` deltaP `42.8819` edge `0.0747` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.1676` n `54` status `ready` deltaP `42.8819` edge `0.0747` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.4861` n `74` status `ready` deltaP `30.0253` edge `0.0481` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6706` n `74` status `ready` deltaP `25.0891` edge `0.2752` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1792` n `54` status `ready` deltaP `18.6258` edge `0.0102` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1792` n `54` status `ready` deltaP `18.6258` edge `0.0102` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.6952` n `83` status `ready` deltaP `14.3329` edge `0.0066` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5471` n `83` status `ready` deltaP `12.0662` edge `0.0133` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2423` n `83` status `ready` deltaP `8.7223` edge `0.0005` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1652` n `83` status `ready` deltaP `12.8471` edge `-0.0015` maxDD `-0.7036`
- `news_risk_high->crypto_major_1h` score `-0.0422` n `83` status `ready` deltaP `3.3331` edge `0.0693` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0441` n `83` status `ready` deltaP `2.1283` edge `0.0807` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
