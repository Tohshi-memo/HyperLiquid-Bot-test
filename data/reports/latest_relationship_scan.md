# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T09:52:23.789390+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9985`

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

- `market_context_high->unknown_24h` score `827.3075` n `33` status `ready` deltaP `2.0833` edge `68.9284` maxDD `0.0`
- `market_context_high->unknown_4h` score `399.5743` n `33` status `ready` deltaP `3.2197` edge `33.2869` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.2448` n `46` status `ready` deltaP `48.0903` edge `5.4498` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.9756` n `46` status `ready` deltaP `4.4064` edge `4.8173` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.5467` n `46` status `ready` deltaP `33.8542` edge `3.9032` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2431` n `33` status `ready` deltaP `40.1042` edge `2.0029` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.3862` n `33` status `ready` deltaP `41.1955` edge `1.0353` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.8329` n `46` status `ready` deltaP `33.5825` edge `1.0294` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.6264` n `46` status `ready` deltaP `32.0387` edge `0.7942` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2546` n `46` status `ready` deltaP `56.8539` edge `0.3131` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.2489` n `46` status `ready` deltaP `45.2748` edge `0.4345` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.5632` n `33` status `ready` deltaP `30.8239` edge `0.4318` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.2245` n `46` status `ready` deltaP `25.6694` edge `0.4272` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.2454` n `46` status `ready` deltaP `54.7189` edge `0.0851` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.9515` n `46` status `ready` deltaP `39.6664` edge `0.153` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.6322` n `33` status `ready` deltaP `23.1661` edge `0.2823` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9087` n `33` status `ready` deltaP `9.7079` edge `0.2079` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.5102` n `33` status `ready` deltaP `17.5979` edge `0.1306` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4829` n `46` status `ready` deltaP `31.2765` edge `0.0165` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.3127` n `33` status `ready` deltaP `29.0562` edge `0.0362` maxDD `-0.3081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
