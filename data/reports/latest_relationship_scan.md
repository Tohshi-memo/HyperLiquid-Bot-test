# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T09:07:27.662385+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11686`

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

- `news_risk_high->unknown_24h` score `644.2571` n `74` status `ready` deltaP `2.0833` edge `53.6742` maxDD `0.0`
- `market_context_high->unknown_24h` score `601.058` n `118` status `ready` deltaP `1.2358` edge `50.0843` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `142.8729` n `58` status `ready` deltaP `10.061` edge `11.839` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `142.8729` n `58` status `ready` deltaP `10.061` edge `11.839` maxDD `0.0`
- `market_context_high->unknown_4h` score `59.0105` n `198` status `ready` deltaP `5.5155` edge `4.8897` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `1.0266` n `74` status `ready` deltaP `18.4904` edge `0.0055` maxDD `-0.4576`
- `news_risk_high->unknown_1h` score `0.8943` n `74` status `ready` deltaP `-4.8551` edge `0.1345` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `0.7168` n `74` status `ready` deltaP `22.0392` edge `-0.0461` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.4948` n `74` status `ready` deltaP `14.8442` edge `0.0002` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.4545` n `74` status `ready` deltaP `9.4635` edge `0.0006` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1415` n `74` status `ready` deltaP `6.3198` edge `-0.0004` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0467` n `58` status `ready` deltaP `8.9728` edge `-0.0004` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0467` n `58` status `ready` deltaP `8.9728` edge `-0.0004` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.2033` n `210` status `ready` deltaP `7.1158` edge `-0.0002` maxDD `-0.8642`
- `news_risk_high->crypto_alt_1h` score `-0.2391` n `74` status `ready` deltaP `5.4014` edge `0.0319` maxDD `-3.8849`
- `risk_on_high->fx_1h` score `-0.2566` n `58` status `ready` deltaP `2.101` edge `0.0005` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2566` n `58` status `ready` deltaP `2.101` edge `0.0005` maxDD `-0.1253`
- `news_risk_high->index_1h` score `-0.3309` n `74` status `ready` deltaP `-2.2536` edge `-0.0002` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.3311` n `210` status `ready` deltaP `3.4146` edge `-0.0008` maxDD `-0.486`
- `news_risk_high->commodity_24h` score `-0.4003` n `74` status `ready` deltaP `9.9849` edge `0.1104` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
