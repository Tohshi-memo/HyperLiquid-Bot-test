# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T02:37:33.565987+00:00`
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

- `market_context_high->unknown_24h` score `493.9112` n `182` status `ready` deltaP `0.8651` edge `41.1535` maxDD `0.0`
- `news_risk_high->unknown_24h` score `479.1572` n `74` status `ready` deltaP `0.8651` edge `39.924` maxDD `0.0`
- `risk_on_high->unknown_24h` score `388.1624` n `58` status `ready` deltaP `0.8651` edge `32.3411` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `388.1624` n `58` status `ready` deltaP `0.8651` edge `32.3411` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.5268` n `233` status `ready` deltaP `6.1702` edge `11.0117` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.0607` n `58` status `ready` deltaP `9.6037` edge `8.1077` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.0607` n `58` status `ready` deltaP `9.6037` edge `8.1077` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.9845` n `74` status `ready` deltaP `-6.0527` edge `0.9` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0257` n `58` status `ready` deltaP `34.1248` edge `0.0458` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0257` n `58` status `ready` deltaP `34.1248` edge `0.0458` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.5173` n `74` status `ready` deltaP `21.8554` edge `0.2771` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.7984` n `74` status `ready` deltaP `21.5748` edge `-0.0362` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.7683` n `74` status `ready` deltaP `16.3563` edge `-0.0018` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.6557` n `74` status `ready` deltaP `11.8587` edge `0.0014` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6311` n `74` status `ready` deltaP `16.3686` edge `0.0014` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.5694` n `182` status `ready` deltaP `18.7213` edge `0.0274` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.1353` n `58` status `ready` deltaP `10.4972` edge `0.0008` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1353` n `58` status `ready` deltaP `10.4972` edge `0.0008` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0994` n `74` status `ready` deltaP `5.721` edge `-0.0018` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1258` n `58` status `ready` deltaP `4.4962` edge `0.0013` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
