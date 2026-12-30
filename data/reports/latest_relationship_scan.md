# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T01:52:32.113207+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12734`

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

- `news_risk_high->unknown_24h` score `384.9681` n `74` status `ready` deltaP `0.8666` edge `32.0749` maxDD `0.0`
- `market_context_high->unknown_24h` score `350.5749` n `224` status `ready` deltaP `0.8666` edge `29.2088` maxDD `0.0`
- `risk_on_high->unknown_24h` score `340.6545` n `56` status `ready` deltaP `0.8666` edge `28.3821` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `340.6545` n `56` status `ready` deltaP `0.8666` edge `28.3821` maxDD `0.0`
- `risk_on_high->unknown_4h` score `121.7968` n `56` status `ready` deltaP `7.7744` edge `10.0979` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `121.7968` n `56` status `ready` deltaP `7.7744` edge `10.0979` maxDD `0.0`
- `market_context_high->unknown_4h` score `94.4046` n `259` status `ready` deltaP `3.5273` edge `7.8608` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `20.0959` n `74` status `ready` deltaP `-6.8012` edge `1.7476` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.69` n `56` status `ready` deltaP `38.7317` edge `0.0632` maxDD `-0.113`
- `risk_on_and_context->fx_24h` score `3.69` n `56` status `ready` deltaP `38.7317` edge `0.0632` maxDD `-0.113`
- `news_risk_high->commodity_24h` score `1.615` n `74` status `ready` deltaP `25.1159` edge `0.2679` maxDD `-3.596`
- `risk_on_high->unknown_1h` score `1.0854` n `56` status `ready` deltaP `-3.0367` edge `0.1377` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `1.0854` n `56` status `ready` deltaP `-3.0367` edge `0.1377` maxDD `-1.1601`
- `news_risk_high->metal_24h` score `1.0204` n `74` status `ready` deltaP `23.5397` edge `-0.0308` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9034` n `74` status `ready` deltaP `19.1125` edge `0.0058` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8147` n `74` status `ready` deltaP `16.0514` edge `0.0041` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.7872` n `56` status `ready` deltaP `15.3963` edge `0.0074` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.7872` n `56` status `ready` deltaP `15.3963` edge `0.0074` maxDD `-0.2218`
- `news_risk_high->fx_1h` score `0.7132` n `74` status `ready` deltaP `12.4575` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1485` n `74` status `ready` deltaP `6.4695` edge `-0.0005` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
