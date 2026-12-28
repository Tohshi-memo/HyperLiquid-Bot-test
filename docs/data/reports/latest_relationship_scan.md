# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T05:37:37.101342+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12109`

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

- `news_risk_high->unknown_24h` score `720.5472` n `74` status `ready` deltaP `2.4306` edge `60.0294` maxDD `0.0`
- `market_context_high->unknown_24h` score `439.2338` n `104` status `ready` deltaP `1.4691` edge `36.5974` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `140.0818` n `58` status `ready` deltaP `11.128` edge `11.5993` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `140.0818` n `58` status `ready` deltaP `11.128` edge `11.5993` maxDD `0.0`
- `market_context_high->unknown_4h` score `86.0154` n `184` status `ready` deltaP `6.2367` edge `7.1353` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `2.8646` n `74` status `ready` deltaP `-4.1066` edge `0.2937` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.1068` n `74` status `ready` deltaP `19.2526` edge `0.0071` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7588` n `74` status `ready` deltaP `22.0392` edge `-0.0426` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5563` n `74` status `ready` deltaP `10.6611` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5154` n `74` status `ready` deltaP `14.9967` edge `0.0009` maxDD `-0.3012`
- `market_context_high->equity_24h` score `0.233` n `104` status `ready` deltaP `13.4081` edge `0.2673` maxDD `-17.4785`
- `market_context_high->index_24h` score `0.1757` n `104` status `ready` deltaP `19.8851` edge `0.0212` maxDD `-1.8331`
- `news_risk_high->metal_1h` score `0.1594` n `74` status `ready` deltaP `6.6192` edge `-0.0001` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0601` n `58` status `ready` deltaP `9.1253` edge `0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0601` n `58` status `ready` deltaP `9.1253` edge `0.0003` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.1706` n `196` status `ready` deltaP `7.4423` edge `0.0001` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2539` n `74` status `ready` deltaP `5.4014` edge `0.03` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3403` n `74` status `ready` deltaP `-2.4033` edge `-0.0004` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
