# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T17:52:44.468831+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12424`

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

- `news_risk_high->unknown_24h` score `555.2536` n `74` status `ready` deltaP `1.0399` edge `46.2642` maxDD `0.0`
- `market_context_high->unknown_24h` score `539.1828` n `153` status `ready` deltaP `0.3863` edge `44.9337` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `92.4173` n `58` status `ready` deltaP `8.8415` edge `7.6425` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `92.4173` n `58` status `ready` deltaP `8.8415` edge `7.6425` maxDD `0.0`
- `market_context_high->unknown_4h` score `90.819` n `232` status `ready` deltaP `4.9622` edge `7.5441` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9538` n `74` status `ready` deltaP `17.8807` edge `0.0035` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7691` n `74` status `ready` deltaP `22.1532` edge `-0.0425` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.579` n `74` status `ready` deltaP `10.9605` edge `0.001` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.5774` n `74` status `ready` deltaP `15.9304` edge `0.1961` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.5082` n `74` status `ready` deltaP `14.9967` edge `0.0003` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.3297` n `153` status `ready` deltaP `15.9955` edge `0.0256` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1236` n `74` status `ready` deltaP `6.0204` edge `-0.0007` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0554` n `58` status `ready` deltaP `9.1253` edge `-0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0554` n `58` status `ready` deltaP `9.1253` edge `-0.0003` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1756` n `58` status `ready` deltaP `3.598` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1756` n `58` status `ready` deltaP `3.598` edge `0.0009` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2339` n `239` status `ready` deltaP `6.543` edge `-0.0003` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.4045` n `239` status `ready` deltaP `2.0325` edge `-0.001` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.4251` n `74` status `ready` deltaP `-3.9003` edge `-0.0013` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.43` n `74` status `ready` deltaP `3.1559` edge `0.0224` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
