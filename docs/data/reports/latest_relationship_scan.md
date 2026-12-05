# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T04:07:30.169956+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6618`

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

- `market_context_high->unknown_4h` score `454.8916` n `98` status `ready` deltaP `1.7702` edge `37.9025` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `15.8577` n `98` status `ready` deltaP `25.5917` edge `2.4743` maxDD `-36.9501`
- `market_context_high->equity_24h` score `11.8254` n `98` status `ready` deltaP `21.9601` edge `0.8587` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `6.9833` n `98` status `ready` deltaP `25.812` edge `1.0159` maxDD `-15.0818`
- `market_context_high->commodity_24h` score `6.2184` n `98` status `ready` deltaP `41.2273` edge `0.3357` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.4806` n `98` status `ready` deltaP `25.8681` edge `0.1176` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `2.1305` n `98` status `ready` deltaP `12.7706` edge `0.6857` maxDD `-28.4828`
- `market_context_high->crypto_alt_24h` score `1.665` n `98` status `ready` deltaP `20.8156` edge `1.3853` maxDD `-91.5159`
- `market_context_high->fx_1h` score `0.5321` n `98` status `ready` deltaP `10.7082` edge `0.0013` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.1461` n `98` status `ready` deltaP `3.5256` edge `0.1677` maxDD `-11.1316`
- `market_context_high->equity_4h` score `0.1368` n `98` status `ready` deltaP `4.5639` edge `0.1637` maxDD `-4.7935`
- `market_context_high->commodity_1h` score `-0.2284` n `98` status `ready` deltaP `3.8647` edge `0.0011` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3542` n `98` status `ready` deltaP `14.1298` edge `0.0401` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.4513` n `98` status `ready` deltaP `5.1829` edge `-0.0015` maxDD `-1.3194`
- `market_context_high->index_1h` score `-0.5814` n `98` status `ready` deltaP `-4.1641` edge `-0.0001` maxDD `-0.4006`
- `market_context_high->commodity_4h` score `-0.6833` n `98` status `ready` deltaP `-0.6595` edge `0.0487` maxDD `-1.0997`
- `market_context_high->crypto_alt_1h` score `-0.8008` n `98` status `ready` deltaP `-0.7058` edge `0.105` maxDD `-12.5698`
- `market_context_high->equity_1h` score `-0.9815` n `98` status `ready` deltaP `-3.3484` edge `-0.0117` maxDD `-3.6783`
- `market_context_high->index_4h` score `-1.1047` n `98` status `ready` deltaP `-6.8598` edge `0.0238` maxDD `-0.5756`
- `market_context_high->metal_1h` score `-1.698` n `98` status `ready` deltaP `-9.5381` edge `-0.0154` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
