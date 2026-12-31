# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T08:22:29.386615+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12525`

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

- `news_risk_high->unknown_24h` score `395.7274` n `83` status `ready` deltaP `0.8681` edge `32.9715` maxDD `0.0`
- `risk_on_high->unknown_24h` score `395.0038` n `54` status `ready` deltaP `0.8681` edge `32.9112` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `395.0038` n `54` status `ready` deltaP `0.8681` edge `32.9112` maxDD `0.0`
- `market_context_high->unknown_24h` score `317.9722` n `225` status `ready` deltaP `0.8681` edge `26.4919` maxDD `0.0`
- `risk_on_high->unknown_4h` score `134.6158` n `54` status `ready` deltaP `6.4024` edge `11.1753` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `134.6158` n `54` status `ready` deltaP `6.4024` edge `11.1753` maxDD `0.0`
- `market_context_high->unknown_4h` score `64.7658` n `235` status `ready` deltaP `2.1471` edge `5.4001` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `37.4713` n `83` status `ready` deltaP `-6.1034` edge `3.1909` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.5948` n `54` status `ready` deltaP `56.5972` edge `0.1022` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.5948` n `54` status `ready` deltaP `56.5972` edge `0.1022` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.3937` n `83` status `ready` deltaP `41.0663` edge `0.2168` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8701` n `83` status `ready` deltaP `27.8908` edge `0.2821` maxDD `-3.596`
- `risk_on_high->unknown_1h` score `1.8104` n `54` status `ready` deltaP `-5.3448` edge `0.2135` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `1.8104` n `54` status `ready` deltaP `-5.3448` edge `0.2135` maxDD `-1.1601`
- `risk_on_high->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `0.9114` n `83` status `ready` deltaP `14.418` edge `0.2508` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7519` n `83` status `ready` deltaP `16.4671` edge `-0.0029` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6366` n `83` status `ready` deltaP `14.162` edge `0.0108` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.3256` n `83` status `ready` deltaP `10.2193` edge `0.0012` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
