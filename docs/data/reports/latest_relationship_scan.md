# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T14:22:32.198553+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12360`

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

- `market_context_high->unknown_24h` score `643.3162` n `139` status `ready` deltaP `1.0137` edge `53.6073` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `566.9466` n `74` status `ready` deltaP `1.7331` edge `47.234` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.6296` n `218` status `ready` deltaP `5.4753` edge `8.5249` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `101.9427` n `58` status `ready` deltaP `9.6037` edge `8.4312` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `101.9427` n `58` status `ready` deltaP `9.6037` edge `8.4312` maxDD `0.0`
- `news_risk_high->metal_4h` score `0.938` n `74` status `ready` deltaP `17.7282` edge `0.0032` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.6995` n `74` status `ready` deltaP `22.1532` edge `-0.0483` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.567` n `74` status `ready` deltaP `10.8108` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5082` n `74` status `ready` deltaP `14.9967` edge `0.0003` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1204` n `74` status `ready` deltaP `6.0204` edge `-0.0011` maxDD `-0.221`
- `news_risk_high->commodity_24h` score `0.1158` n `74` status `ready` deltaP `13.5041` edge `0.1531` maxDD `-3.596`
- `market_context_high->fx_24h` score `0.0555` n `139` status `ready` deltaP `13.0332` edge `0.0225` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.0554` n `58` status `ready` deltaP `9.1253` edge `-0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0554` n `58` status `ready` deltaP `9.1253` edge `-0.0003` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1834` n `58` status `ready` deltaP `3.4483` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1834` n `58` status `ready` deltaP `3.4483` edge `0.0009` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2193` n `230` status `ready` deltaP `6.7925` edge `-0.0001` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.3246` n `230` status `ready` deltaP `3.4783` edge `-0.0004` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.3893` n `74` status `ready` deltaP `-3.3015` edge `-0.0007` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.405` n `74` status `ready` deltaP `3.605` edge `0.0226` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
