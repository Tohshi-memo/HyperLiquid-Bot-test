# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T14:07:45.175264+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8838`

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

- `market_context_high->unknown_24h` score `961.4982` n `33` status `ready` deltaP `3.4722` edge `80.1017` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.26` n `39` status `ready` deltaP `4.5028` edge `72.8322` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.0163` n `39` status `ready` deltaP `-4.2201` edge `54.9559` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.4792` n `33` status `ready` deltaP `9.1648` edge `26.7351` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `195.0796` n `37` status `ready` deltaP `4.7419` edge `16.2442` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.3264` n `33` status `ready` deltaP `26.7204` edge `1.2484` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.074` n `33` status `ready` deltaP `24.8106` edge `1.0857` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.3343` n `33` status `ready` deltaP `23.0429` edge `0.6261` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.1262` n `33` status `ready` deltaP `27.3043` edge `0.2036` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.0699` n `33` status `ready` deltaP `38.8416` edge `0.2979` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.2425` n `33` status `ready` deltaP `31.2974` edge `0.0861` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.8429` n `39` status `ready` deltaP `30.9162` edge `0.1846` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8404` n `37` status `ready` deltaP `28.9691` edge `0.0666` maxDD `-0.8425`
- `market_context_high->commodity_4h` score `1.3008` n `33` status `ready` deltaP `17.1425` edge `0.0928` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `1.2662` n `39` status `ready` deltaP `18.5937` edge `0.0157` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1826` n `39` status `ready` deltaP `18.9259` edge `0.007` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.9846` n `37` status `ready` deltaP `17.4098` edge `0.0326` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.4859` n `33` status `ready` deltaP `10.4352` edge `0.0221` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4303` n `39` status `ready` deltaP `9.9164` edge `0.0222` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3029` n `39` status `ready` deltaP `8.9744` edge `0.0047` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
