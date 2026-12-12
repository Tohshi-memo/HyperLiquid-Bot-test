# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T09:37:25.648351+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9973`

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

- `market_context_high->unknown_24h` score `822.1811` n `33` status `ready` deltaP `2.0833` edge `68.5012` maxDD `0.0`
- `market_context_high->unknown_4h` score `396.3271` n `33` status `ready` deltaP `3.2197` edge `33.0163` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.2376` n `46` status `ready` deltaP `48.0903` edge `5.4492` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.2496` n `46` status `ready` deltaP `4.4064` edge `4.7568` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.5263` n `46` status `ready` deltaP `33.8542` edge `3.9015` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2659` n `33` status `ready` deltaP `40.1042` edge `2.0048` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.4738` n `33` status `ready` deltaP `41.1955` edge `1.0426` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.8557` n `46` status `ready` deltaP `33.5825` edge `1.0313` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.714` n `46` status `ready` deltaP `32.0387` edge `0.8015` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2558` n `46` status `ready` deltaP `56.8539` edge `0.3132` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.2158` n `46` status `ready` deltaP `45.1012` edge `0.4329` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.5428` n `33` status `ready` deltaP `30.8239` edge `0.4301` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.2965` n `46` status `ready` deltaP `25.6694` edge `0.4332` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.2454` n `46` status `ready` deltaP `54.7189` edge `0.0851` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.9726` n `46` status `ready` deltaP `39.84` edge `0.1536` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.7042` n `33` status `ready` deltaP `23.1661` edge `0.2883` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.8907` n `33` status `ready` deltaP `9.7079` edge `0.2064` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.5313` n `33` status `ready` deltaP `17.7715` edge `0.1312` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4829` n `46` status `ready` deltaP `31.2765` edge `0.0165` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.294` n `33` status `ready` deltaP `28.8826` edge `0.0358` maxDD `-0.3081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
