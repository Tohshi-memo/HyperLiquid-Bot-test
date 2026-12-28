# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T13:22:35.378137+00:00`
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

- `market_context_high->unknown_24h` score `598.7573` n `135` status `ready` deltaP `0.9924` edge `49.8942` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `594.0018` n `74` status `ready` deltaP `1.7331` edge `49.4886` maxDD `0.0`
- `risk_on_high->unknown_4h` score `120.7665` n `58` status `ready` deltaP `10.061` edge `9.9968` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `120.7665` n `58` status `ready` deltaP `10.061` edge `9.9968` maxDD `0.0`
- `market_context_high->unknown_4h` score `73.4353` n `214` status `ready` deltaP `5.8554` edge `6.0895` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9672` n `74` status `ready` deltaP `18.0331` edge `0.0036` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7103` n `74` status `ready` deltaP `22.1532` edge `-0.0474` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5299` n `74` status `ready` deltaP `10.3617` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.507` n `74` status `ready` deltaP `14.9967` edge `0.0002` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1508` n `74` status `ready` deltaP `6.4695` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `news_risk_high->commodity_24h` score `0.001` n `74` status `ready` deltaP `12.8109` edge `0.143` maxDD `-3.596`
- `market_context_high->fx_24h` score `-0.044` n `135` status `ready` deltaP `12.074` edge `0.0206` maxDD `-1.0474`
- `risk_on_high->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2274` n `226` status `ready` deltaP `6.6372` edge `-0.0001` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.3218` n `226` status `ready` deltaP `3.5332` edge `-0.0004` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.3551` n `74` status `ready` deltaP `-2.7027` edge `-0.0003` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.3676` n `74` status `ready` deltaP `4.0541` edge `0.0244` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
