# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T21:37:29.596589+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12110`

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

- `news_risk_high->unknown_24h` score `1023.702` n `32` status `ready` deltaP `8.1456` edge `85.2542` maxDD `0.0`
- `news_risk_high->unknown_1h` score `21.1849` n `74` status `ready` deltaP `-3.0587` edge `1.8134` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9243` n `32` status `ready` deltaP `46.263` edge `0.1142` maxDD `-0.3143`
- `market_context_high->equity_24h` score `3.4656` n `106` status `ready` deltaP `19.0314` edge `0.4787` maxDD `-17.009`
- `news_risk_high->metal_24h` score `3.3446` n `32` status `ready` deltaP `43.8475` edge `-0.0136` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.513` n `32` status `ready` deltaP `32.0299` edge `0.0212` maxDD `-0.0254`
- `market_context_high->index_24h` score `1.6705` n `106` status `ready` deltaP `23.9037` edge `0.0412` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.2899` n `74` status `ready` deltaP `22.6063` edge `0.0` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.1314` n `106` status `ready` deltaP `15.5456` edge `0.0901` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7501` n `74` status `ready` deltaP `17.4357` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2138` n `74` status `ready` deltaP `7.9665` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2469` n `74` status `ready` deltaP `5.7008` edge `0.0289` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.2779` n `125` status `ready` deltaP `5.2467` edge `0.0011` maxDD `-0.7365`
- `news_risk_high->index_1h` score `-0.278` n `74` status `ready` deltaP `-1.056` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.5451` n `125` status `ready` deltaP `3.9557` edge `0.0069` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.6427` n `74` status `ready` deltaP `2.4074` edge `-0.0034` maxDD `-5.2699`
- `market_context_high->commodity_4h` score `-0.7001` n `115` status `ready` deltaP `6.82` edge `-0.0043` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.816` n `115` status `ready` deltaP `-1.5641` edge `0.0115` maxDD `-0.7887`
- `news_risk_high->crypto_alt_4h` score `-0.8534` n `74` status `ready` deltaP `12.7925` edge `0.0431` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
