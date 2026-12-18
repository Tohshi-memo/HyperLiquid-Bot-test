# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T04:52:31.731522+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8957`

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

- `news_risk_high->unknown_4h` score `925.7306` n `39` status `ready` deltaP `5.5699` edge `77.1143` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `747.4158` n `32` status `ready` deltaP `3.4722` edge `62.2615` maxDD `0.0`
- `news_risk_high->unknown_24h` score `567.4635` n `39` status `ready` deltaP `-4.2201` edge `47.3265` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `219.16` n `37` status `ready` deltaP `4.4425` edge `18.2529` maxDD `-0.5344`
- `market_context_high->unknown_4h` score `101.0297` n `37` status `ready` deltaP `-2.954` edge `8.4883` maxDD `-1.9569`
- `news_risk_high->unknown_1h` score `13.581` n `39` status `ready` deltaP `7.8382` edge `1.0966` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.8085` n `32` status `ready` deltaP `20.4861` edge `0.7468` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.7954` n `32` status `ready` deltaP `16.4931` edge `0.5346` maxDD `-4.5951`
- `market_context_high->equity_24h` score `2.9953` n `32` status `ready` deltaP `18.75` edge `0.2098` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `2.9722` n `32` status `ready` deltaP `32.9861` edge `0.1824` maxDD `-1.034`
- `market_context_high->metal_24h` score `2.9671` n `32` status `ready` deltaP `23.0903` edge `0.1351` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.5978` n `37` status `ready` deltaP `27.023` edge `0.0574` maxDD `-0.6858`
- `market_context_high->index_24h` score `2.486` n `32` status `ready` deltaP `28.125` edge `0.0442` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.2556` n `37` status `ready` deltaP `14.8649` edge `0.0273` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.2053` n `37` status `ready` deltaP `9.7644` edge `0.0708` maxDD `-0.5028`
- `news_risk_high->commodity_24h` score `1.1806` n `39` status `ready` deltaP `22.4092` edge `0.0282` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.8792` n `39` status `ready` deltaP `16.3071` edge `-0.0013` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.2031` n `39` status `ready` deltaP `7.9265` edge `-0.0011` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1211` n `39` status `ready` deltaP `6.7152` edge `0.0039` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
