# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T20:52:29.769274+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13121`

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

- `risk_on_high->unknown_24h` score `415.3546` n `54` status `ready` deltaP `0.8681` edge `34.6071` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `415.3546` n `54` status `ready` deltaP `0.8681` edge `34.6071` maxDD `0.0`
- `news_risk_high->unknown_24h` score `409.447` n `74` status `ready` deltaP `0.8681` edge `34.1148` maxDD `0.0`
- `market_context_high->unknown_24h` score `275.5342` n `238` status `ready` deltaP `0.8681` edge `22.9554` maxDD `0.0`
- `risk_on_high->unknown_4h` score `98.2044` n `54` status `ready` deltaP `7.4695` edge `8.1339` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.2044` n `54` status `ready` deltaP `7.4695` edge `8.1339` maxDD `0.0`
- `market_context_high->unknown_4h` score `80.2176` n `241` status `ready` deltaP `2.9052` edge `6.6827` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.142` n `83` status `ready` deltaP `-5.6543` edge `2.9938` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.77` n `54` status `ready` deltaP `48.6111` edge `0.0867` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.77` n `54` status `ready` deltaP `48.6111` edge `0.0867` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8022` n `74` status `ready` deltaP `36.6225` edge `0.1138` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8632` n `74` status `ready` deltaP `25.0891` edge `0.2999` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.6196` n `74` status `ready` deltaP `13.1428` edge `0.3501` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `1.0267` n `83` status `ready` deltaP `16.4671` edge `0.02` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6087` n `83` status `ready` deltaP `12.9644` edge `0.0152` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.2239` n `83` status `ready` deltaP `5.1295` edge `0.0795` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `0.2209` n `83` status `ready` deltaP `3.6253` edge `0.0928` maxDD `-3.8849`
- `news_risk_high->fx_1h` score `0.2174` n `83` status `ready` deltaP `8.2732` edge `0.0003` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
