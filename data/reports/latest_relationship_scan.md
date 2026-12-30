# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T10:52:31.283409+00:00`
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

- `risk_on_high->unknown_24h` score `395.2486` n `54` status `ready` deltaP `0.8681` edge `32.9316` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `395.2486` n `54` status `ready` deltaP `0.8681` edge `32.9316` maxDD `0.0`
- `news_risk_high->unknown_24h` score `389.341` n `74` status `ready` deltaP `0.8681` edge `32.4393` maxDD `0.0`
- `market_context_high->unknown_24h` score `386.0266` n `219` status `ready` deltaP `0.8681` edge `32.1631` maxDD `0.0`
- `risk_on_high->unknown_4h` score `86.2644` n `54` status `ready` deltaP `7.4695` edge `7.1389` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `86.2644` n `54` status `ready` deltaP `7.4695` edge `7.1389` maxDD `0.0`
- `market_context_high->unknown_4h` score `49.8991` n `254` status `ready` deltaP `3.1388` edge `4.1546` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `33.6203` n `83` status `ready` deltaP `-4.9058` edge `2.862` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.1592` n `54` status `ready` deltaP `42.8819` edge `0.074` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.1592` n `54` status `ready` deltaP `42.8819` edge `0.074` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.4031` n `74` status `ready` deltaP `29.6781` edge `0.0435` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6558` n `74` status `ready` deltaP `25.0891` edge `0.2733` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1792` n `54` status `ready` deltaP `18.6258` edge `0.0102` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1792` n `54` status `ready` deltaP `18.6258` edge `0.0102` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.6904` n `83` status `ready` deltaP `14.3329` edge `0.0062` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5277` n `83` status `ready` deltaP `11.7668` edge `0.0128` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2509` n `83` status `ready` deltaP `8.872` edge `0.0006` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1652` n `83` status `ready` deltaP `12.8471` edge `-0.0015` maxDD `-0.7036`
- `news_risk_high->crypto_alt_1h` score `-0.0021` n `83` status `ready` deltaP `2.4277` edge `0.0822` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `-0.0039` n `83` status `ready` deltaP `3.6325` edge `0.0705` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
