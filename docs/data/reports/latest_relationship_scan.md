# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T10:22:57.265852+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11704`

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

- `news_risk_high->unknown_24h` score `631.0604` n `74` status `ready` deltaP `2.0797` edge `52.5745` maxDD `0.0`
- `market_context_high->unknown_24h` score `600.44` n `123` status `ready` deltaP `1.2667` edge `50.0326` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `141.4701` n `58` status `ready` deltaP `10.0457` edge `11.7222` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `141.4701` n `58` status `ready` deltaP `10.0457` edge `11.7222` maxDD `0.0`
- `market_context_high->unknown_4h` score `53.599` n `203` status `ready` deltaP `5.6122` edge `4.4381` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `1.0397` n `74` status `ready` deltaP `18.5795` edge `0.006` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7343` n `74` status `ready` deltaP `22.1532` edge `-0.0454` maxDD `-0.2877`
- `news_risk_high->unknown_1h` score `0.7096` n `74` status `ready` deltaP `-5.3042` edge `0.1221` maxDD `-1.2083`
- `news_risk_high->fx_4h` score `0.484` n `74` status `ready` deltaP `14.7702` edge `-0.0002` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.4533` n `74` status `ready` deltaP `9.4635` edge `0.0005` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.143` n `74` status `ready` deltaP `6.3198` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0397` n `58` status `ready` deltaP `8.8988` edge `-0.0008` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0397` n `58` status `ready` deltaP `8.8988` edge `-0.0008` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.1588` n `214` status `ready` deltaP `7.9257` edge `0.0001` maxDD `-0.8642`
- `risk_on_high->fx_1h` score `-0.2573` n `58` status `ready` deltaP `2.101` edge `0.0004` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2573` n `58` status `ready` deltaP `2.101` edge `0.0004` maxDD `-0.1253`
- `market_context_high->fx_1h` score `-0.2832` n `214` status `ready` deltaP `4.2602` edge `-0.0003` maxDD `-0.486`
- `news_risk_high->crypto_alt_1h` score `-0.2921` n `74` status `ready` deltaP `4.8026` edge `0.0291` maxDD `-3.8849`
- `news_risk_high->commodity_24h` score `-0.2952` n `74` status `ready` deltaP `10.7311` edge `0.1189` maxDD `-3.596`
- `news_risk_high->index_1h` score `-0.3302` n `74` status `ready` deltaP `-2.2536` edge `-0.0001` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
