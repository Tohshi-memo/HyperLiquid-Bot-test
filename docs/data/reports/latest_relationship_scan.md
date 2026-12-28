# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T11:52:29.964620+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11794`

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

- `news_risk_high->unknown_24h` score `618.2744` n `74` status `ready` deltaP `2.0797` edge `51.509` maxDD `0.0`
- `market_context_high->unknown_24h` score `580.7451` n `129` status `ready` deltaP `1.3045` edge `48.3911` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `132.9513` n `58` status `ready` deltaP `10.0457` edge `11.0123` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `132.9513` n `58` status `ready` deltaP `10.0457` edge `11.0123` maxDD `0.0`
- `market_context_high->unknown_4h` score `59.9908` n `209` status `ready` deltaP `5.7395` edge `4.9699` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `1.001` n `74` status `ready` deltaP `18.2751` edge `0.0048` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7175` n `74` status `ready` deltaP `22.1532` edge `-0.0468` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.4916` n `74` status `ready` deltaP `9.9126` edge `0.0007` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4864` n `74` status `ready` deltaP `14.7702` edge `0.0` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1516` n `74` status `ready` deltaP `6.4695` edge `-0.0001` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0413` n `58` status `ready` deltaP `8.8988` edge `-0.0006` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0413` n `58` status `ready` deltaP `8.8988` edge `-0.0006` maxDD `-0.2748`
- `news_risk_high->commodity_24h` score `-0.1506` n `74` status `ready` deltaP `11.771` edge `0.1305` maxDD `-3.596`
- `market_context_high->index_1h` score `-0.1931` n `220` status `ready` deltaP `7.2673` edge `0.0001` maxDD `-0.8642`
- `market_context_high->fx_24h` score `-0.2004` n `129` status `ready` deltaP `10.5236` edge `0.0179` maxDD `-1.0474`
- `risk_on_high->fx_1h` score `-0.2324` n `58` status `ready` deltaP `2.5501` edge `0.0006` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2324` n `58` status `ready` deltaP `2.5501` edge `0.0006` maxDD `-0.1253`
- `news_risk_high->index_1h` score `-0.3302` n `74` status `ready` deltaP `-2.2536` edge `-0.0001` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.3388` n `74` status `ready` deltaP `4.3535` edge `0.0261` maxDD `-3.8849`
- `market_context_high->fx_1h` score `-0.3418` n `220` status `ready` deltaP `3.1927` edge `-0.0007` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
