# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T07:37:40.551486+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11995`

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

- `news_risk_high->unknown_24h` score `668.3802` n `74` status `ready` deltaP `2.2569` edge `55.6833` maxDD `0.0`
- `market_context_high->unknown_24h` score `574.7102` n `112` status `ready` deltaP `1.364` edge `47.8878` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.5599` n `58` status `ready` deltaP `10.2134` edge `11.5619` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.5599` n `58` status `ready` deltaP `10.2134` edge `11.5619` maxDD `0.0`
- `market_context_high->unknown_4h` score `68.1001` n `192` status `ready` deltaP `5.5259` edge `5.6471` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `1.1883` n `74` status `ready` deltaP `-4.406` edge `0.156` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `0.9962` n `74` status `ready` deltaP `18.1855` edge `0.005` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.724` n `74` status `ready` deltaP `22.0392` edge `-0.0455` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.4996` n `74` status `ready` deltaP `14.8442` edge `0.0006` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.4928` n `74` status `ready` deltaP `9.9126` edge `0.0008` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1508` n `74` status `ready` deltaP `6.4695` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0498` n `58` status `ready` deltaP `8.9728` edge `0.0` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0498` n `58` status `ready` deltaP `8.9728` edge `0.0` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.2075` n `204` status `ready` deltaP `6.8216` edge `-0.0002` maxDD `-0.7507`
- `news_risk_high->crypto_alt_1h` score `-0.2266` n `74` status `ready` deltaP `5.5511` edge `0.0325` maxDD `-3.8849`
- `risk_on_high->fx_1h` score `-0.2317` n `58` status `ready` deltaP `2.5501` edge `0.0007` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2317` n `58` status `ready` deltaP `2.5501` edge `0.0007` maxDD `-0.1253`
- `news_risk_high->index_1h` score `-0.3309` n `74` status `ready` deltaP `-2.2536` edge `-0.0002` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.3808` n `204` status `ready` deltaP `2.5332` edge `-0.0013` maxDD `-0.486`
- `market_context_high->metal_1h` score `-0.4581` n `204` status `ready` deltaP `5.9528` edge `-0.0012` maxDD `-2.111`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
