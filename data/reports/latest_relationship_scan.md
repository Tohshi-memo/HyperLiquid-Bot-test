# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T06:52:31.323903+00:00`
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

- `news_risk_high->unknown_24h` score `693.4332` n `74` status `ready` deltaP `2.4306` edge `57.7699` maxDD `0.0`
- `market_context_high->unknown_24h` score `503.8538` n `109` status `ready` deltaP `1.5132` edge `41.9821` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.7065` n `58` status `ready` deltaP `10.3659` edge `11.5731` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.7065` n `58` status `ready` deltaP `10.3659` edge `11.5731` maxDD `0.0`
- `market_context_high->unknown_4h` score `74.6355` n `189` status `ready` deltaP `5.604` edge `6.1912` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `1.0983` n `74` status `ready` deltaP `-4.5557` edge `0.1495` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.0254` n `74` status `ready` deltaP `18.4904` edge `0.0054` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7348` n `74` status `ready` deltaP `22.0392` edge `-0.0446` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5299` n `74` status `ready` deltaP `10.3617` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5008` n `74` status `ready` deltaP `14.8442` edge `0.0007` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1391` n `74` status `ready` deltaP `6.3198` edge `-0.0007` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0506` n `58` status `ready` deltaP `8.9728` edge `0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0506` n `58` status `ready` deltaP `8.9728` edge `0.0001` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.1669` n `201` status `ready` deltaP `7.5133` edge `0.0001` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2414` n `74` status `ready` deltaP `5.5511` edge `0.0306` maxDD `-3.8849`
- `market_context_high->index_24h` score `-0.2432` n `109` status `ready` deltaP `16.9741` edge `0.015` maxDD `-2.4137`
- `news_risk_high->index_1h` score `-0.3395` n `74` status `ready` deltaP `-2.4033` edge `-0.0003` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.3952` n `201` status `ready` deltaP `2.2872` edge `-0.0015` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
