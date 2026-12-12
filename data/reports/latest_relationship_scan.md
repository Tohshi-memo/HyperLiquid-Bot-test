# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T06:52:32.814327+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9735`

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

- `market_context_high->unknown_24h` score `756.4175` n `33` status `ready` deltaP `2.0833` edge `63.0209` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.9553` n `33` status `ready` deltaP `2.7624` edge `30.8217` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.779` n `46` status `ready` deltaP `49.6528` edge `5.4839` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.7861` n `46` status `ready` deltaP `4.2567` edge `4.8025` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.9152` n `46` status `ready` deltaP `35.0694` edge `3.9258` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9491` n `33` status `ready` deltaP `42.0139` edge `2.049` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2072` n `33` status `ready` deltaP `42.2626` edge `1.0966` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.5389` n `46` status `ready` deltaP `35.4922` edge `1.0755` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.4474` n `46` status `ready` deltaP `33.1058` edge `0.8555` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.4052` n `46` status `ready` deltaP `57.8955` edge `0.3187` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `7.9316` n `33` status `ready` deltaP `32.0391` edge `0.4544` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.8566` n `46` status `ready` deltaP `43.1915` edge `0.4157` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7141` n `46` status `ready` deltaP `25.6694` edge `0.468` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2165` n `46` status `ready` deltaP `41.7497` edge `0.1612` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `5.1408` n `46` status `ready` deltaP `53.6519` edge `0.0835` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `5.1218` n `33` status `ready` deltaP `23.1661` edge `0.3231` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9687` n `33` status `ready` deltaP `10.0073` edge `0.2109` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7753` n `33` status `ready` deltaP `19.6812` edge `0.1388` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4975` n `46` status `ready` deltaP `31.4289` edge `0.0167` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3384` n `46` status `ready` deltaP `10.2708` edge `0.2548` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
