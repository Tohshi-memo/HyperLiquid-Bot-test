# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T15:07:31.181187+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12378`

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

- `market_context_high->unknown_24h` score `612.1264` n `142` status `ready` deltaP `0.8556` edge `51.0092` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `566.82` n `74` status `ready` deltaP `1.5598` edge `47.2246` maxDD `0.0`
- `risk_on_high->unknown_4h` score `101.7753` n `58` status `ready` deltaP `9.1463` edge `8.4203` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `101.7753` n `58` status `ready` deltaP `9.1463` edge `8.4203` maxDD `0.0`
- `market_context_high->unknown_4h` score `95.8487` n `221` status `ready` deltaP `5.0739` edge `7.9625` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9404` n `74` status `ready` deltaP `17.7282` edge `0.0034` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7031` n `74` status `ready` deltaP `22.1532` edge `-0.048` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6054` n `74` status `ready` deltaP `11.2599` edge `0.0012` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.507` n `74` status `ready` deltaP `14.9967` edge `0.0002` maxDD `-0.3012`
- `news_risk_high->commodity_24h` score `0.2083` n `74` status `ready` deltaP `14.024` edge `0.1615` maxDD `-3.596`
- `news_risk_high->metal_1h` score `0.129` n `74` status `ready` deltaP `6.1701` edge `-0.001` maxDD `-0.221`
- `market_context_high->fx_24h` score `0.1235` n `142` status `ready` deltaP `13.7172` edge `0.0236` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1585` n `58` status `ready` deltaP `3.8974` edge `0.0011` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1585` n `58` status `ready` deltaP `3.8974` edge `0.0011` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2072` n `233` status `ready` deltaP `7.0417` edge `-0.0002` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.3371` n `233` status `ready` deltaP `3.2388` edge `-0.0004` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.408` n `74` status `ready` deltaP `-3.6009` edge `-0.0011` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.4136` n `74` status `ready` deltaP `3.4553` edge `0.0225` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
