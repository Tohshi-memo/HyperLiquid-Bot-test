# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T17:52:38.076903+00:00`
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

- `risk_on_high->unknown_24h` score `409.4122` n `54` status `ready` deltaP `0.8681` edge `34.1119` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `409.4122` n `54` status `ready` deltaP `0.8681` edge `34.1119` maxDD `0.0`
- `news_risk_high->unknown_24h` score `403.5046` n `74` status `ready` deltaP `0.8681` edge `33.6196` maxDD `0.0`
- `market_context_high->unknown_24h` score `283.9738` n `238` status `ready` deltaP `0.8681` edge `23.6587` maxDD `0.0`
- `risk_on_high->unknown_4h` score `99.2688` n `54` status `ready` deltaP `7.4695` edge `8.2226` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `99.2688` n `54` status `ready` deltaP `7.4695` edge `8.2226` maxDD `0.0`
- `market_context_high->unknown_4h` score `70.1148` n `250` status `ready` deltaP `3.0695` edge `5.8397` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3184` n `83` status `ready` deltaP `-5.6543` edge `3.0085` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.5649` n `54` status `ready` deltaP `46.5277` edge `0.0835` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.5649` n `54` status `ready` deltaP `46.5277` edge `0.0835` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.4748` n `74` status `ready` deltaP `34.5392` edge `0.1004` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8211` n `74` status `ready` deltaP `25.0891` edge `0.2945` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.0971` n `74` status `ready` deltaP `11.0595` edge `0.297` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9453` n `54` status `ready` deltaP `15.8819` edge `0.009` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9453` n `54` status `ready` deltaP `15.8819` edge `0.009` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.828` n `83` status `ready` deltaP `14.9427` edge `0.0136` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5822` n `83` status `ready` deltaP `12.5153` edge `0.0148` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1691` n `83` status `ready` deltaP `7.375` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.0314` n `83` status `ready` deltaP `2.7271` edge `0.083` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.0285` n `83` status `ready` deltaP `3.9319` edge `0.0712` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
