# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T06:37:29.622627+00:00`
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

- `market_context_high->unknown_24h` score `751.3115` n `33` status `ready` deltaP `2.0833` edge `62.5954` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.8867` n `33` status `ready` deltaP `2.6099` edge `30.817` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.8265` n `46` status `ready` deltaP `49.8264` edge `5.4867` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.7705` n `46` status `ready` deltaP `4.107` edge `4.8022` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.9638` n `46` status `ready` deltaP `35.2431` edge `3.9287` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0098` n `33` status `ready` deltaP `42.1875` edge `2.0529` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.235` n `33` status `ready` deltaP `42.415` edge `1.0979` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.5996` n `46` status `ready` deltaP `35.6658` edge `1.0794` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.4752` n `46` status `ready` deltaP `33.2582` edge `0.8568` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.4299` n `46` status `ready` deltaP `58.0692` edge `0.3196` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `7.9803` n `33` status `ready` deltaP `32.2128` edge `0.4573` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.8211` n `46` status `ready` deltaP `43.0178` edge `0.4139` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7237` n `46` status `ready` deltaP `25.6694` edge `0.4688` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2388` n `46` status `ready` deltaP `41.9233` edge `0.1619` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.1314` n `33` status `ready` deltaP `23.1661` edge `0.3239` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.1262` n `46` status `ready` deltaP `53.4994` edge `0.0833` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9627` n `33` status `ready` deltaP `10.0073` edge `0.2104` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7976` n `33` status `ready` deltaP `19.8548` edge `0.1395` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5109` n `46` status `ready` deltaP `31.5814` edge `0.0168` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3324` n `46` status `ready` deltaP `10.2708` edge `0.2543` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
