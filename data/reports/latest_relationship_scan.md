# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T03:37:34.324050+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8236`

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

- `market_context_high->fx_1h` score `0.7895` n `72` status `ready` deltaP `12.9491` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.3142` n `72` status `ready` deltaP `8.6212` edge `0.0083` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1707` n `72` status `ready` deltaP `6.4953` edge `0.0032` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0887` n `72` status `ready` deltaP `2.3287` edge `0.0077` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.3373` n `72` status `ready` deltaP `4.4411` edge `-0.0126` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.4909` n `72` status `ready` deltaP `-1.497` edge `-0.0036` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6416` n `72` status `ready` deltaP `2.0326` edge `0.0052` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.328` n `72` status `ready` deltaP `-5.3643` edge `-0.007` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.3253` n `72` status `ready` deltaP `-21.0027` edge `-0.0003` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7597` n `72` status `ready` deltaP `-17.0901` edge `-0.1644` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1792` n `72` status `ready` deltaP `-22.6456` edge `-0.0225` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4857` n `72` status `ready` deltaP `-9.8054` edge `-0.1131` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.4438` n `72` status `ready` deltaP `-9.0278` edge `-0.2763` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-19.463` n `72` status `ready` deltaP `-31.521` edge `-0.6523` maxDD `-49.4247`
- `market_context_high->unknown_4h` score `-578.506` n `72` status `ready` deltaP `3.3198` edge `-48.2243` maxDD `-0.2001`
- `market_context_high->unknown_1h` score `-1117.8139` n `72` status `ready` deltaP `1.4388` edge `-93.1491` maxDD `-0.2652`
- `news_risk_high->unknown_4h` score `330.9764` n `20` status `thin_sample` deltaP `6.0976` edge `41.3314` maxDD `0.0`
- `risk_on_high->unknown_4h` score `28.2388` n `2` status `thin_sample` deltaP `6.0976` edge `35.2579` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `28.2388` n `2` status `thin_sample` deltaP `6.0976` edge `35.2579` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `23.9699` n `20` status `thin_sample` deltaP `45.4861` edge `2.693` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
