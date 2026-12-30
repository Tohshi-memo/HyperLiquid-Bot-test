# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T18:02:47.357250+00:00`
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

- `risk_on_high->unknown_24h` score `409.9606` n `54` status `ready` deltaP `0.8681` edge `34.1576` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `409.9606` n `54` status `ready` deltaP `0.8681` edge `34.1576` maxDD `0.0`
- `news_risk_high->unknown_24h` score `404.053` n `74` status `ready` deltaP `0.8681` edge `33.6653` maxDD `0.0`
- `market_context_high->unknown_24h` score `283.195` n `238` status `ready` deltaP `0.8681` edge `23.5938` maxDD `0.0`
- `risk_on_high->unknown_4h` score `97.1784` n `54` status `ready` deltaP `7.4695` edge `8.0484` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.1784` n `54` status `ready` deltaP `7.4695` edge `8.0484` maxDD `0.0`
- `market_context_high->unknown_4h` score `69.4714` n `249` status `ready` deltaP `3.0518` edge `5.7862` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3064` n `83` status `ready` deltaP `-5.6543` edge `3.0075` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.5812` n `54` status `ready` deltaP `46.7013` edge `0.0837` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.5812` n `54` status `ready` deltaP `46.7013` edge `0.0837` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.5067` n `74` status `ready` deltaP `34.7128` edge `0.1019` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8242` n `74` status `ready` deltaP `25.0891` edge `0.2949` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.1537` n `74` status `ready` deltaP `11.2331` edge `0.3031` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9453` n `54` status `ready` deltaP `15.8819` edge `0.009` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9453` n `54` status `ready` deltaP `15.8819` edge `0.009` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.851` n `83` status `ready` deltaP `15.0951` edge `0.0145` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5915` n `83` status `ready` deltaP `12.665` edge `0.015` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1614` n `83` status `ready` deltaP `7.2253` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.0572` n `83` status `ready` deltaP `4.0816` edge `0.0726` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `0.0566` n `83` status `ready` deltaP `2.8768` edge `0.0841` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
