# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T02:22:26.036801+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `7850`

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

- `market_context_high->fx_1h` score `0.8015` n `72` status `ready` deltaP `13.0988` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.3386` n `72` status `ready` deltaP `8.9261` edge `0.0083` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.2115` n `72` status `ready` deltaP `6.9444` edge `0.0036` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0786` n `72` status `ready` deltaP `2.4784` edge `0.008` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.2828` n `72` status `ready` deltaP `5.1896` edge `-0.0106` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.4652` n `72` status `ready` deltaP `-1.0479` edge `-0.0033` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6136` n `72` status `ready` deltaP `2.3374` edge `0.0055` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.2797` n `72` status `ready` deltaP `-4.9152` edge `-0.0038` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.3269` n `72` status `ready` deltaP `-21.0027` edge `-0.0005` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.6912` n `72` status `ready` deltaP `-16.3279` edge `-0.1607` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1379` n `72` status `ready` deltaP `-22.1883` edge `-0.0221` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4713` n `72` status `ready` deltaP `-9.8054` edge `-0.1119` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.4102` n `72` status `ready` deltaP `-9.0278` edge `-0.2735` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-19.4798` n `72` status `ready` deltaP `-31.521` edge `-0.6537` maxDD `-49.4247`
- `market_context_high->unknown_4h` score `-571.306` n `72` status `ready` deltaP `3.3198` edge `-47.6243` maxDD `-0.2001`
- `market_context_high->unknown_1h` score `-1138.1659` n `72` status `ready` deltaP `1.4388` edge `-94.8451` maxDD `-0.2652`
- `news_risk_high->unknown_4h` score `335.7764` n `20` status `thin_sample` deltaP `6.0976` edge `41.9314` maxDD `0.0`
- `risk_on_high->unknown_4h` score `28.7188` n `2` status `thin_sample` deltaP `6.0976` edge `35.8579` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `28.7188` n `2` status `thin_sample` deltaP `6.0976` edge `35.8579` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `23.73` n `20` status `thin_sample` deltaP `44.6181` edge `2.6688` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
