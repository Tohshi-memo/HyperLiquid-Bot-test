# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T16:07:56.548329+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12380`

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

- `market_context_high->unknown_24h` score `585.2819` n `146` status `ready` deltaP `0.355` edge `48.7755` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `562.2616` n `74` status `ready` deltaP `1.0399` edge `46.8482` maxDD `0.0`
- `risk_on_high->unknown_4h` score `98.8625` n `58` status `ready` deltaP `8.8415` edge `8.1796` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.8625` n `58` status `ready` deltaP `8.8415` edge `8.1796` maxDD `0.0`
- `market_context_high->unknown_4h` score `92.5589` n `225` status `ready` deltaP `4.8415` edge `7.6899` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9538` n `74` status `ready` deltaP `17.8807` edge `0.0035` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7247` n `74` status `ready` deltaP `22.1532` edge `-0.0462` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6042` n `74` status `ready` deltaP `11.2599` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5046` n `74` status `ready` deltaP `14.9967` edge `0.0` maxDD `-0.3012`
- `news_risk_high->commodity_24h` score `0.3356` n `74` status `ready` deltaP `14.7173` edge `0.1732` maxDD `-3.596`
- `market_context_high->fx_24h` score `0.2049` n `146` status `ready` deltaP `14.5854` edge `0.0246` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1204` n `74` status `ready` deltaP `6.0204` edge `-0.0011` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.053` n `58` status `ready` deltaP `9.1253` edge `-0.0006` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.053` n `58` status `ready` deltaP `9.1253` edge `-0.0006` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1593` n `58` status `ready` deltaP `3.8974` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1593` n `58` status `ready` deltaP `3.8974` edge `0.001` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.1976` n `237` status `ready` deltaP `7.1799` edge `0.0001` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.3873` n `237` status `ready` deltaP `2.3478` edge `-0.0009` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.4166` n `74` status `ready` deltaP `-3.7506` edge `-0.0012` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.4417` n `74` status `ready` deltaP `3.1559` edge `0.0209` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
