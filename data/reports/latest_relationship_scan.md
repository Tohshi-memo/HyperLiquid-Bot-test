# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T00:52:51.083729+00:00`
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

- `risk_on_high->unknown_24h` score `420.3898` n `54` status `ready` deltaP `0.8681` edge `35.0267` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.3898` n `54` status `ready` deltaP `0.8681` edge `35.0267` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.4822` n `74` status `ready` deltaP `0.8681` edge `34.5344` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.8394` n `229` status `ready` deltaP `0.8681` edge `26.6475` maxDD `0.0`
- `risk_on_high->unknown_4h` score `124.3734` n `54` status `ready` deltaP `7.0122` edge `10.3177` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `124.3734` n `54` status `ready` deltaP `7.0122` edge `10.3177` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.6091` n `239` status `ready` deltaP `2.8281` edge `4.6325` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.9608` n `83` status `ready` deltaP `-5.804` edge `2.9797` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.0414` n `54` status `ready` deltaP `51.3888` edge `0.0908` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.0414` n `54` status `ready` deltaP `51.3888` edge `0.0908` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.1961` n `74` status `ready` deltaP `39.4003` edge `0.1281` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `1.9919` n `74` status `ready` deltaP `15.9206` edge `0.3793` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8445` n `74` status `ready` deltaP `25.0891` edge `0.2975` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0622` n `54` status `ready` deltaP `17.2538` edge `0.0096` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0622` n `54` status `ready` deltaP `17.2538` edge `0.0096` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.0182` n `83` status `ready` deltaP `16.3147` edge `0.0203` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2088` n `83` status `ready` deltaP `8.1235` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.0892` n `83` status `ready` deltaP `11.4751` edge `-0.0021` maxDD `-0.7036`
- `news_risk_high->crypto_alt_1h` score `0.0002` n `83` status `ready` deltaP `2.7271` edge `0.0804` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
