# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T11:22:28.033952+00:00`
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

- `market_context_high->unknown_24h` score `857.9867` n `33` status `ready` deltaP `2.0833` edge `71.485` maxDD `0.0`
- `market_context_high->unknown_4h` score `419.3695` n `33` status `ready` deltaP `3.2197` edge `34.9365` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `69.7703` n `46` status `ready` deltaP `5.0052` edge `5.7962` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.3588` n `46` status `ready` deltaP `48.0903` edge `5.4593` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.8296` n `46` status `ready` deltaP `34.375` edge `3.9233` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2143` n `33` status `ready` deltaP `40.1042` edge `2.0005` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `14.9678` n `33` status `ready` deltaP `40.5857` edge `1.0045` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.8041` n `46` status `ready` deltaP `33.5825` edge `1.027` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.208` n `46` status `ready` deltaP `31.4289` edge `0.7634` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.4198` n `46` status `ready` deltaP `46.3165` edge `0.4418` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.2872` n `46` status `ready` deltaP `57.2011` edge `0.3135` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `7.8461` n `33` status `ready` deltaP `31.3447` edge `0.4519` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `5.9617` n `46` status `ready` deltaP `25.6694` edge `0.4053` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1724` n `46` status `ready` deltaP `53.9567` edge `0.0841` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8441` n `46` status `ready` deltaP `38.6247` edge `0.151` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.3694` n `33` status `ready` deltaP `23.1661` edge `0.2604` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.7552` n `33` status `ready` deltaP `9.1091` edge `0.1991` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.4817` n `46` status `ready` deltaP `31.2765` edge `0.0164` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.42` n `33` status `ready` deltaP `30.0979` edge `0.0382` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.4029` n `33` status `ready` deltaP `16.5562` edge `0.1286` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
