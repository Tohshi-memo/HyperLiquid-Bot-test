# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T02:07:55.049231+00:00`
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

- `news_risk_high->unknown_24h` score `384.9717` n `74` status `ready` deltaP `0.8666` edge `32.0752` maxDD `0.0`
- `risk_on_high->unknown_24h` score `365.3313` n `55` status `ready` deltaP `0.8666` edge `30.4385` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `365.3313` n `55` status `ready` deltaP `0.8666` edge `30.4385` maxDD `0.0`
- `market_context_high->unknown_24h` score `356.7081` n `223` status `ready` deltaP `0.8666` edge `29.7199` maxDD `0.0`
- `risk_on_high->unknown_4h` score `130.6408` n `55` status `ready` deltaP `7.7744` edge `10.8349` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `130.6408` n `55` status `ready` deltaP `7.7744` edge `10.8349` maxDD `0.0`
- `market_context_high->unknown_4h` score `96.2117` n `258` status `ready` deltaP `3.5108` edge `8.0115` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `20.0647` n `74` status `ready` deltaP `-6.8012` edge `1.745` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.8613` n `55` status `ready` deltaP `40.3876` edge `0.0658` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `3.8613` n `55` status `ready` deltaP `40.3876` edge `0.0658` maxDD `-0.0622`
- `risk_on_high->unknown_1h` score `3.5015` n `55` status `ready` deltaP `-3.3614` edge `0.3412` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `3.5015` n `55` status `ready` deltaP `-3.3614` edge `0.3412` maxDD `-1.1601`
- `news_risk_high->commodity_24h` score `1.6127` n `74` status `ready` deltaP `25.1159` edge `0.2676` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.0475` n `74` status `ready` deltaP `23.713` edge `-0.0297` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.9244` n `55` status `ready` deltaP `16.3803` edge `0.0081` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9244` n `55` status `ready` deltaP `16.3803` edge `0.0081` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8888` n `74` status `ready` deltaP `18.9601` edge `0.0056` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8111` n `74` status `ready` deltaP `16.0514` edge `0.0038` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.712` n `74` status `ready` deltaP `12.4575` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1399` n `74` status `ready` deltaP `6.3198` edge `-0.0006` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
