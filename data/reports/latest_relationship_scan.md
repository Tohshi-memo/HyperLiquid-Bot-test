# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T05:52:34.220527+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12085`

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

- `news_risk_high->unknown_24h` score `711.9672` n `74` status `ready` deltaP `2.4306` edge `59.3144` maxDD `0.0`
- `market_context_high->unknown_24h` score `467.035` n `105` status `ready` deltaP `1.4782` edge `38.9141` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.9868` n `58` status `ready` deltaP `10.9756` edge `11.5924` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.9868` n `58` status `ready` deltaP `10.9756` edge `11.5924` maxDD `0.0`
- `market_context_high->unknown_4h` score `83.7541` n `185` status `ready` deltaP `6.1107` edge `6.9477` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `2.795` n `74` status `ready` deltaP `-4.1066` edge `0.2879` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.0898` n `74` status `ready` deltaP `19.1002` edge `0.0067` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7552` n `74` status `ready` deltaP `22.0392` edge `-0.0429` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5563` n `74` status `ready` deltaP `10.6611` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5275` n `74` status `ready` deltaP `15.1491` edge `0.0009` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1594` n `74` status `ready` deltaP `6.6192` edge `-0.0001` maxDD `-0.221`
- `market_context_high->index_24h` score `0.0911` n `105` status `ready` deltaP `19.2807` edge `0.02` maxDD `-1.9488`
- `risk_on_high->fx_4h` score `0.068` n `58` status `ready` deltaP `9.2777` edge `0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.068` n `58` status `ready` deltaP `9.2777` edge `0.0003` maxDD `-0.2748`
- `market_context_high->equity_24h` score `-0.1102` n `105` status `ready` deltaP `12.7579` edge `0.2503` maxDD `-18.9589`
- `market_context_high->index_1h` score `-0.1857` n `197` status `ready` deltaP `7.1522` edge `0.0001` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2523` n `74` status `ready` deltaP `5.4014` edge `0.0302` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3395` n `74` status `ready` deltaP `-2.4033` edge `-0.0003` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
