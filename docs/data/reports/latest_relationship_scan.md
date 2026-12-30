# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T14:22:35.417022+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `402.0706` n `54` status `ready` deltaP `0.8681` edge `33.5001` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `402.0706` n `54` status `ready` deltaP `0.8681` edge `33.5001` maxDD `0.0`
- `news_risk_high->unknown_24h` score `396.163` n `74` status `ready` deltaP `0.8681` edge `33.0078` maxDD `0.0`
- `market_context_high->unknown_24h` score `337.579` n `228` status `ready` deltaP `0.8681` edge `28.1258` maxDD `0.0`
- `risk_on_high->unknown_4h` score `105.042` n `54` status `ready` deltaP `7.4695` edge `8.7037` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `105.042` n `54` status `ready` deltaP `7.4695` edge `8.7037` maxDD `0.0`
- `market_context_high->unknown_4h` score `68.6767` n `254` status `ready` deltaP `3.1388` edge `5.7194` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `39.3216` n `83` status `ready` deltaP `-5.3549` edge `3.3401` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.3164` n `54` status `ready` deltaP `44.0972` edge `0.079` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.3164` n `54` status `ready` deltaP `44.0972` edge `0.079` maxDD `-0.0622`
- `risk_on_high->unknown_1h` score `3.7339` n `54` status `ready` deltaP `-4.5963` edge `0.3688` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `3.7339` n `54` status `ready` deltaP `-4.5963` edge `0.3688` maxDD `-1.1601`
- `news_risk_high->metal_24h` score `2.9707` n `74` status `ready` deltaP `32.1086` edge `0.0746` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7322` n `74` status `ready` deltaP `25.0891` edge `0.2831` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1012` n `54` status `ready` deltaP `17.7111` edge `0.0098` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1012` n `54` status `ready` deltaP `17.7111` edge `0.0098` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7144` n `83` status `ready` deltaP `14.3329` edge `0.0082` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.53` n `83` status `ready` deltaP `11.9165` edge `0.0121` maxDD `-0.221`
- `news_risk_high->equity_24h` score `0.2602` n `74` status `ready` deltaP `8.6289` edge `0.2059` maxDD `-8.4057`
- `news_risk_high->fx_1h` score `0.2011` n `83` status `ready` deltaP `7.9738` edge `0.0002` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
