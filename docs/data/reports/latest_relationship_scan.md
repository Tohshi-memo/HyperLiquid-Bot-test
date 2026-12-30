# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T12:22:37.117200+00:00`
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

- `risk_on_high->unknown_24h` score `398.1538` n `54` status `ready` deltaP `0.8681` edge `33.1737` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `398.1538` n `54` status `ready` deltaP `0.8681` edge `33.1737` maxDD `0.0`
- `news_risk_high->unknown_24h` score `392.2462` n `74` status `ready` deltaP `0.8681` edge `32.6814` maxDD `0.0`
- `market_context_high->unknown_24h` score `382.5838` n `220` status `ready` deltaP `0.8681` edge `31.8762` maxDD `0.0`
- `risk_on_high->unknown_4h` score `92.5188` n `54` status `ready` deltaP `7.4695` edge `7.6601` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `92.5188` n `54` status `ready` deltaP `7.4695` edge `7.6601` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.1535` n `254` status `ready` deltaP `3.1388` edge `4.6758` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.6079` n `83` status `ready` deltaP `-4.7561` edge `2.9433` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.1844` n `54` status `ready` deltaP `42.8819` edge `0.0761` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.1844` n `54` status `ready` deltaP `42.8819` edge `0.0761` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.6592` n `74` status `ready` deltaP `30.7197` edge `0.0579` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6979` n `74` status `ready` deltaP `25.0891` edge `0.2787` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.178` n `54` status `ready` deltaP `18.6258` edge `0.0101` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.178` n `54` status `ready` deltaP `18.6258` edge `0.0101` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.706` n `83` status `ready` deltaP `14.3329` edge `0.0075` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5666` n `83` status `ready` deltaP `12.3656` edge `0.0138` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2338` n `83` status `ready` deltaP `8.5726` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1645` n `83` status `ready` deltaP `12.8471` edge `-0.0016` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.058` n `54` status `ready` deltaP `5.6498` edge `0.0023` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.058` n `54` status `ready` deltaP `5.6498` edge `0.0023` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
