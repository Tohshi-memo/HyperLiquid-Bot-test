# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T01:22:32.389322+00:00`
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

- `risk_on_high->unknown_24h` score `420.1774` n `54` status `ready` deltaP `0.8681` edge `35.009` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.1774` n `54` status `ready` deltaP `0.8681` edge `35.009` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.2698` n `74` status `ready` deltaP `0.8681` edge `34.5167` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.627` n `229` status `ready` deltaP `0.8681` edge `26.6298` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.7698` n `54` status `ready` deltaP `7.0122` edge `10.2674` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.7698` n `54` status `ready` deltaP `7.0122` edge `10.2674` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.0055` n `239` status `ready` deltaP `2.8281` edge `4.5822` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.9116` n `83` status `ready` deltaP `-5.804` edge `2.9756` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.0776` n `54` status `ready` deltaP `51.7361` edge `0.0915` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.0776` n `54` status `ready` deltaP `51.7361` edge `0.0915` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.2418` n `74` status `ready` deltaP `39.7475` edge `0.1296` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.0333` n `74` status `ready` deltaP `16.2678` edge `0.3823` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8344` n `74` status `ready` deltaP `25.0891` edge `0.2962` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.089` n `54` status `ready` deltaP `17.5587` edge `0.0098` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.089` n `54` status `ready` deltaP `17.5587` edge `0.0098` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.0375` n `83` status `ready` deltaP `16.4671` edge `0.0209` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.618` n `83` status `ready` deltaP `13.1141` edge `0.0154` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2166` n `83` status `ready` deltaP `8.2732` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1066` n `83` status `ready` deltaP `11.78` edge `-0.0019` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0751` n `54` status `ready` deltaP `5.3504` edge `0.0021` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
