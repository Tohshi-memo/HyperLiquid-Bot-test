# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T12:07:29.276458+00:00`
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

- `risk_on_high->unknown_24h` score `397.6846` n `54` status `ready` deltaP `0.8681` edge `33.1346` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `397.6846` n `54` status `ready` deltaP `0.8681` edge `33.1346` maxDD `0.0`
- `news_risk_high->unknown_24h` score `391.777` n `74` status `ready` deltaP `0.8681` edge `32.6423` maxDD `0.0`
- `market_context_high->unknown_24h` score `388.4626` n `219` status `ready` deltaP `0.8681` edge `32.3661` maxDD `0.0`
- `risk_on_high->unknown_4h` score `91.1928` n `54` status `ready` deltaP `7.4695` edge `7.5496` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `91.1928` n `54` status `ready` deltaP `7.4695` edge `7.5496` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.8275` n `254` status `ready` deltaP `3.1388` edge `4.5653` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.6354` n `83` status `ready` deltaP `-4.6064` edge `2.9446` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.1796` n `54` status `ready` deltaP `42.8819` edge `0.0757` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.1796` n `54` status `ready` deltaP `42.8819` edge `0.0757` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.6177` n `74` status `ready` deltaP `30.5461` edge `0.0556` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6932` n `74` status `ready` deltaP `25.0891` edge `0.2781` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.178` n `54` status `ready` deltaP `18.6258` edge `0.0101` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.178` n `54` status `ready` deltaP `18.6258` edge `0.0101` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7036` n `83` status `ready` deltaP `14.3329` edge `0.0073` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5666` n `83` status `ready` deltaP `12.3656` edge `0.0138` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2415` n `83` status `ready` deltaP `8.7223` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1645` n `83` status `ready` deltaP `12.8471` edge `-0.0016` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0502` n `54` status `ready` deltaP `5.7995` edge `0.0023` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0502` n `54` status `ready` deltaP `5.7995` edge `0.0023` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
