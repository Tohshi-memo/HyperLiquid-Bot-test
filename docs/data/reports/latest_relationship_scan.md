# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T19:37:38.656408+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12454`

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

- `risk_on_high->unknown_24h` score `828.1173` n `34` status `ready` deltaP `0.8666` edge `69.004` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `828.1173` n `34` status `ready` deltaP `0.8666` edge `69.004` maxDD `0.0`
- `market_context_high->unknown_24h` score `626.6337` n `155` status `ready` deltaP `0.8666` edge `52.2137` maxDD `0.0`
- `news_risk_high->unknown_24h` score `516.5661` n `74` status `ready` deltaP `0.8666` edge `43.0414` maxDD `0.0`
- `market_context_high->unknown_4h` score `111.126` n `234` status `ready` deltaP `5.2702` edge `9.2343` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `78.9411` n `58` status `ready` deltaP `8.689` edge `6.5205` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `78.9411` n `58` status `ready` deltaP `8.689` edge `6.5205` maxDD `0.0`
- `risk_on_high->fx_24h` score `3.0195` n `34` status `ready` deltaP `33.6426` edge `0.0485` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0195` n `34` status `ready` deltaP `33.6426` edge `0.0485` maxDD `-0.3591`
- `news_risk_high->metal_4h` score `0.9964` n `74` status `ready` deltaP `18.338` edge `0.004` maxDD `-0.4576`
- `news_risk_high->commodity_24h` score `0.8027` n `74` status `ready` deltaP `17.1436` edge `0.2169` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.7967` n `74` status `ready` deltaP `22.1532` edge `-0.0402` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.579` n `74` status `ready` deltaP `10.9605` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5349` n `74` status `ready` deltaP `15.3016` edge `0.0005` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.2348` n `155` status `ready` deltaP `16.375` edge `0.0257` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1134` n `74` status `ready` deltaP `5.8707` edge `-0.001` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0728` n `58` status `ready` deltaP `9.4302` edge `-0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0728` n `58` status `ready` deltaP `9.4302` edge `-0.0001` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1756` n `58` status `ready` deltaP `3.598` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1756` n `58` status `ready` deltaP `3.598` edge `0.0009` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
