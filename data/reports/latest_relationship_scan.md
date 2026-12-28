# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T02:07:39.138555+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12243`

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

- `news_risk_high->unknown_24h` score `781.92` n `74` status `ready` deltaP `2.4306` edge `65.1438` maxDD `0.0`
- `risk_on_high->unknown_4h` score `294.6062` n `44` status `ready` deltaP `11.4329` edge `24.4743` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `294.6062` n `44` status `ready` deltaP `11.4329` edge `24.4743` maxDD `0.0`
- `market_context_high->unknown_24h` score `283.3971` n `90` status `ready` deltaP `1.3195` edge `23.612` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `121.8563` n `170` status `ready` deltaP `6.1388` edge `10.1227` maxDD `-0.3812`
- `market_context_high->equity_24h` score `4.0411` n `90` status `ready` deltaP `23.6806` edge `0.4415` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.3578` n `74` status `ready` deltaP `-3.6575` edge `0.3318` maxDD `-1.2083`
- `market_context_high->index_24h` score `1.9854` n `90` status `ready` deltaP `29.4097` edge `0.0349` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.0598` n `74` status `ready` deltaP `19.1002` edge `0.0042` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7852` n `74` status `ready` deltaP `22.0392` edge `-0.0404` maxDD `-0.2877`
- `market_context_high->metal_24h` score `0.729` n `90` status `ready` deltaP `10.8681` edge `0.0623` maxDD `-2.587`
- `news_risk_high->fx_1h` score `0.6305` n `74` status `ready` deltaP `11.5593` edge `0.0013` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5859` n `74` status `ready` deltaP `15.7589` edge `0.0017` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.4327` n `44` status `ready` deltaP `15.4518` edge `0.0059` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.4327` n `44` status `ready` deltaP `15.4518` edge `0.0059` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1368` n `74` status `ready` deltaP `6.1701` edge `0.0` maxDD `-0.221`
- `market_context_high->equity_4h` score `0.0922` n `170` status `ready` deltaP `10.6349` edge `0.0821` maxDD `-6.9607`
- `market_context_high->index_4h` score `0.0508` n `170` status `ready` deltaP `9.4781` edge `0.0094` maxDD `-0.9525`
- `risk_on_high->fx_1h` score `-0.0258` n `56` status `ready` deltaP `6.1056` edge `0.0032` maxDD `-0.1104`
- `risk_on_and_context->fx_1h` score `-0.0258` n `56` status `ready` deltaP `6.1056` edge `0.0032` maxDD `-0.1104`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
