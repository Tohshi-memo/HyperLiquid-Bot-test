# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T03:22:28.845178+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12118`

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

- `news_risk_high->unknown_24h` score `763.8756` n `74` status `ready` deltaP `2.4306` edge `63.6401` maxDD `0.0`
- `market_context_high->unknown_24h` score `326.7181` n `95` status `ready` deltaP `1.378` edge `27.2217` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `228.576` n `49` status `ready` deltaP `11.2805` edge `18.9728` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.576` n `49` status `ready` deltaP `11.2805` edge `18.9728` maxDD `0.0`
- `market_context_high->unknown_4h` score `108.2098` n `175` status `ready` deltaP `6.1376` edge `8.9855` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.155` n `74` status `ready` deltaP `-3.9569` edge `0.3169` maxDD `-1.2083`
- `market_context_high->equity_24h` score `2.8771` n `95` status `ready` deltaP `19.8757` edge `0.3907` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.0874` n `74` status `ready` deltaP `19.1002` edge `0.0065` maxDD `-0.4576`
- `market_context_high->index_24h` score `0.9118` n `95` status `ready` deltaP `25.8973` edge `0.0306` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `0.784` n `74` status `ready` deltaP `22.0392` edge `-0.0405` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6209` n `74` status `ready` deltaP `11.4096` edge `0.0015` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5311` n `74` status `ready` deltaP `15.1491` edge `0.0012` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.4672` n `49` status `ready` deltaP `16.2798` edge `0.0048` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.4672` n `49` status `ready` deltaP `16.2798` edge `0.0048` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1461` n `74` status `ready` deltaP `6.3198` edge `0.0002` maxDD `-0.221`
- `market_context_high->metal_24h` score `0.0271` n `95` status `ready` deltaP `6.833` edge `0.0379` maxDD `-3.065`
- `market_context_high->index_1h` score `-0.1128` n `187` status `ready` deltaP `8.5241` edge `0.0003` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1483` n `58` status `ready` deltaP `4.0471` edge `0.0014` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1483` n `58` status `ready` deltaP `4.0471` edge `0.0014` maxDD `-0.1253`
- `market_context_high->index_4h` score `-0.2293` n `175` status `ready` deltaP `8.4756` edge `0.0077` maxDD `-1.4884`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
