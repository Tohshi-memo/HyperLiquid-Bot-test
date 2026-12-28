# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T04:52:34.386782+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12040`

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

- `news_risk_high->unknown_24h` score `740.886` n `74` status `ready` deltaP `2.4306` edge `61.7243` maxDD `0.0`
- `market_context_high->unknown_24h` score `376.9983` n `101` status `ready` deltaP `1.4405` edge `31.4113` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `165.3876` n `55` status `ready` deltaP `11.2805` edge `13.7071` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `165.3876` n `55` status `ready` deltaP `11.2805` edge `13.7071` maxDD `0.0`
- `market_context_high->unknown_4h` score `92.9727` n `181` status `ready` deltaP `6.3081` edge `7.7146` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.0158` n `74` status `ready` deltaP `-3.9569` edge `0.3053` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.1128` n `74` status `ready` deltaP `19.2526` edge `0.0076` maxDD `-0.4576`
- `market_context_high->equity_24h` score `0.8561` n `101` status `ready` deltaP `15.4359` edge `0.3153` maxDD `-17.009`
- `news_risk_high->metal_24h` score `0.7816` n `74` status `ready` deltaP `22.0392` edge `-0.0407` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5682` n `74` status `ready` deltaP `10.8108` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.502` n `74` status `ready` deltaP `14.8442` edge `0.0008` maxDD `-0.3012`
- `market_context_high->index_24h` score `0.4339` n `101` status `ready` deltaP `21.7701` edge `0.025` maxDD `-1.4943`
- `risk_on_high->fx_4h` score `0.2397` n `55` status `ready` deltaP `12.2644` edge `0.0024` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2397` n `55` status `ready` deltaP `12.2644` edge `0.0024` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.182` n `74` status `ready` deltaP `6.9186` edge `0.0008` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1384` n `193` status `ready` deltaP `8.0311` edge `0.0003` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1826` n `58` status `ready` deltaP `3.4483` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1826` n `58` status `ready` deltaP `3.4483` edge `0.001` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2383` n `74` status `ready` deltaP `5.5511` edge `0.031` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3574` n `74` status `ready` deltaP `-2.7027` edge `-0.0006` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
