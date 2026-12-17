# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T19:07:29.328964+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9041`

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

- `market_context_high->unknown_24h` score `958.7958` n `33` status `ready` deltaP `3.4722` edge `79.8765` maxDD `0.0`
- `news_risk_high->unknown_4h` score `873.0006` n `39` status `ready` deltaP `5.8748` edge `72.7181` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `656.3139` n `39` status `ready` deltaP `-4.2201` edge `54.7307` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `220.2435` n `38` status `ready` deltaP `-2.2224` edge `18.4179` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `184.8729` n `38` status `ready` deltaP `5.468` edge `15.3888` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `13.0618` n `33` status `ready` deltaP `23.2481` edge `0.9995` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `9.8614` n `33` status `ready` deltaP `21.3384` edge `0.7578` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.9897` n `33` status `ready` deltaP `20.2652` edge `0.3659` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.4299` n `33` status `ready` deltaP `35.3693` edge `0.239` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.3092` n `33` status `ready` deltaP `24.0057` edge `0.1575` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.7282` n `33` status `ready` deltaP `28.6932` edge `0.0606` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.302` n `38` status `ready` deltaP `25.78` edge `0.043` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.2029` n `39` status `ready` deltaP `27.4439` edge `0.1257` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.3338` n `38` status `ready` deltaP `16.0022` edge `0.0269` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0889` n `39` status `ready` deltaP `17.8588` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.9035` n `38` status `ready` deltaP `11.7057` edge `0.0781` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.903` n `39` status `ready` deltaP `16.1547` edge `0.0017` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4547` n `39` status `ready` deltaP `10.2213` edge `0.0233` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1806` n `39` status `ready` deltaP `7.3277` edge `0.0` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0523` n `38` status `ready` deltaP `6.5227` edge `-0.0033` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
