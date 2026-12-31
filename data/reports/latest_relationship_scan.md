# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T01:07:44.523543+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12361`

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

- `risk_on_high->unknown_24h` score `420.277` n `54` status `ready` deltaP `0.8681` edge `35.0173` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.277` n `54` status `ready` deltaP `0.8681` edge `35.0173` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.3694` n `74` status `ready` deltaP `0.8681` edge `34.525` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.7266` n `229` status `ready` deltaP `0.8681` edge `26.6381` maxDD `0.0`
- `risk_on_high->unknown_4h` score `124.0578` n `54` status `ready` deltaP `7.0122` edge `10.2914` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `124.0578` n `54` status `ready` deltaP `7.0122` edge `10.2914` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.2935` n `239` status `ready` deltaP `2.8281` edge `4.6062` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.9188` n `83` status `ready` deltaP `-5.804` edge `2.9762` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.0589` n `54` status `ready` deltaP `51.5625` edge `0.0911` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.0589` n `54` status `ready` deltaP `51.5625` edge `0.0911` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.2196` n `74` status `ready` deltaP `39.5739` edge `0.1289` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.0126` n `74` status `ready` deltaP `16.0942` edge `0.3808` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8406` n `74` status `ready` deltaP `25.0891` edge `0.297` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0756` n `54` status `ready` deltaP `17.4063` edge `0.0097` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0756` n `54` status `ready` deltaP `17.4063` edge `0.0097` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.0351` n `83` status `ready` deltaP `16.4671` edge `0.0207` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2088` n `83` status `ready` deltaP `8.1235` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.0979` n `83` status `ready` deltaP `11.6276` edge `-0.002` maxDD `-0.7036`
- `news_risk_high->crypto_alt_1h` score `-0.0549` n `83` status `ready` deltaP `2.5774` edge `0.0768` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
