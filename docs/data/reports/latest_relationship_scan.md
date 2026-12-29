# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T01:37:54.123683+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12267`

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

- `market_context_high->unknown_24h` score `503.3168` n `178` status `ready` deltaP `0.8651` edge `41.9373` maxDD `0.0`
- `news_risk_high->unknown_24h` score `488.6696` n `74` status `ready` deltaP `0.8651` edge `40.7167` maxDD `0.0`
- `risk_on_high->unknown_24h` score `397.6748` n `58` status `ready` deltaP `0.8651` edge `33.1338` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `397.6748` n `58` status `ready` deltaP `0.8651` edge `33.1338` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.392` n `233` status `ready` deltaP `5.8653` edge `11.0025` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.9259` n `58` status `ready` deltaP `9.2988` edge `8.0985` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.9259` n `58` status `ready` deltaP `9.2988` edge `8.0985` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.9761` n `74` status `ready` deltaP `-6.0527` edge `0.8993` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `2.9944` n `58` status `ready` deltaP `33.7788` edge `0.0455` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `2.9944` n `58` status `ready` deltaP `33.7788` edge `0.0455` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.4313` n `74` status `ready` deltaP `21.1633` edge `0.2707` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.8544` n `74` status `ready` deltaP `22.0939` edge `-0.035` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.8386` n `74` status `ready` deltaP `16.966` edge `0.0` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.6173` n `74` status `ready` deltaP `11.4096` edge `0.0012` maxDD `-0.0655`
- `market_context_high->fx_24h` score `0.5894` n `178` status `ready` deltaP `18.8815` edge `0.028` maxDD `-1.0474`
- `news_risk_high->fx_4h` score `0.5775` n `74` status `ready` deltaP `15.7589` edge `0.001` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.1005` n `58` status `ready` deltaP `9.8875` edge `0.0004` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1005` n `58` status `ready` deltaP `9.8875` edge `0.0004` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.069` n `74` status `ready` deltaP `5.2719` edge `-0.0027` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1507` n `58` status `ready` deltaP `4.0471` edge `0.0011` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
