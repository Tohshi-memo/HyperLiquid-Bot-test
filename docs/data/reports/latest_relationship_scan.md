# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T02:22:51.984779+00:00`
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

- `news_risk_high->unknown_24h` score `778.3296` n `74` status `ready` deltaP `2.4306` edge `64.8446` maxDD `0.0`
- `market_context_high->unknown_24h` score `292.506` n `91` status `ready` deltaP `1.3317` edge `24.371` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `280.4282` n `45` status `ready` deltaP `11.4329` edge `23.2928` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `280.4282` n `45` status `ready` deltaP `11.4329` edge `23.2928` maxDD `0.0`
- `market_context_high->unknown_4h` score `119.1108` n `171` status `ready` deltaP `6.1697` edge `9.8937` maxDD `-0.3812`
- `market_context_high->equity_24h` score `3.812` n `91` status `ready` deltaP `22.9873` edge `0.4312` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.3386` n `74` status `ready` deltaP `-3.8072` edge `0.3312` maxDD `-1.2083`
- `market_context_high->index_24h` score `1.8728` n `91` status `ready` deltaP `28.7775` edge `0.0339` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.0646` n `74` status `ready` deltaP `19.1002` edge `0.0046` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7816` n `74` status `ready` deltaP `22.0392` edge `-0.0407` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6317` n `74` status `ready` deltaP `11.5593` edge `0.0014` maxDD `-0.0655`
- `market_context_high->metal_24h` score `0.6004` n `91` status `ready` deltaP `10.0256` edge `0.0572` maxDD `-2.587`
- `news_risk_high->fx_4h` score `0.5713` n `74` status `ready` deltaP `15.6064` edge `0.0015` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.4611` n `45` status `ready` deltaP `16.0569` edge `0.0055` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.4611` n `45` status `ready` deltaP `16.0569` edge `0.0055` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1368` n `74` status `ready` deltaP `6.1701` edge `0.0` maxDD `-0.221`
- `market_context_high->index_4h` score `-0.0101` n `171` status `ready` deltaP `9.2694` edge `0.009` maxDD `-1.1008`
- `market_context_high->equity_4h` score `-0.0756` n `171` status `ready` deltaP `10.3917` edge `0.0791` maxDD `-7.9787`
- `risk_on_high->fx_1h` score `-0.0826` n `57` status `ready` deltaP `5.1345` edge `0.0024` maxDD `-0.1104`
- `risk_on_and_context->fx_1h` score `-0.0826` n `57` status `ready` deltaP `5.1345` edge `0.0024` maxDD `-0.1104`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
