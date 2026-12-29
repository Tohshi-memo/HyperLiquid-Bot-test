# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T02:22:29.875598+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12649`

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

- `news_risk_high->unknown_24h` score `488.6288` n `74` status `ready` deltaP `0.8651` edge `40.7133` maxDD `0.0`
- `market_context_high->unknown_24h` score `480.6992` n `181` status `ready` deltaP `0.8651` edge `40.0525` maxDD `0.0`
- `risk_on_high->unknown_24h` score `397.634` n `58` status `ready` deltaP `0.8651` edge `33.1304` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `397.634` n `58` status `ready` deltaP `0.8651` edge `33.1304` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.5352` n `233` status `ready` deltaP `6.1702` edge `11.0124` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.0691` n `58` status `ready` deltaP `9.6037` edge `8.1084` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.0691` n `58` status `ready` deltaP `9.6037` edge `8.1084` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.9905` n `74` status `ready` deltaP `-6.0527` edge `0.9005` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0245` n `58` status `ready` deltaP `34.1248` edge `0.0457` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0245` n `58` status `ready` deltaP `34.1248` edge `0.0457` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.4942` n `74` status `ready` deltaP `21.6824` edge `0.2753` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.8195` n `74` status `ready` deltaP `21.7478` edge `-0.0356` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.7877` n `74` status `ready` deltaP `16.5087` edge `-0.0012` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.6425` n `74` status `ready` deltaP `11.709` edge `0.0013` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6177` n `74` status `ready` deltaP `16.2162` edge `0.0013` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.5585` n `181` status `ready` deltaP `18.5695` edge `0.0275` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.1266` n `58` status `ready` deltaP `10.3448` edge `0.0007` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1266` n `58` status `ready` deltaP `10.3448` edge `0.0007` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0901` n `74` status `ready` deltaP `5.5713` edge `-0.002` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1343` n `58` status `ready` deltaP `4.3465` edge `0.0012` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
