# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T03:22:21.820718+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `7836`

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
- `market_context_high->fx_4h` score `0.3264` n `72` status `ready` deltaP `8.7737` edge `0.0083` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1827` n `72` status `ready` deltaP `6.645` edge `0.0032` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0887` n `72` status `ready` deltaP `2.3287` edge `0.0077` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.3264` n `72` status `ready` deltaP `4.5908` edge `-0.0122` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.4909` n `72` status `ready` deltaP `-1.497` edge `-0.0036` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6538` n `72` status `ready` deltaP `1.8801` edge `0.0052` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.3187` n `72` status `ready` deltaP `-5.2146` edge `-0.0068` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.3261` n `72` status `ready` deltaP `-21.0027` edge `-0.0004` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7463` n `72` status `ready` deltaP `-16.9377` edge `-0.1637` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1792` n `72` status `ready` deltaP `-22.6456` edge `-0.0225` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4869` n `72` status `ready` deltaP `-9.8054` edge `-0.1132` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.4462` n `72` status `ready` deltaP `-9.0278` edge `-0.2765` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-19.4738` n `72` status `ready` deltaP `-31.521` edge `-0.6532` maxDD `-49.4247`
- `market_context_high->unknown_4h` score `-575.5636` n `72` status `ready` deltaP `3.3198` edge `-47.9791` maxDD `-0.2001`
- `market_context_high->unknown_1h` score `-1128.6739` n `72` status `ready` deltaP `1.4388` edge `-94.0541` maxDD `-0.2652`
- `news_risk_high->unknown_4h` score `332.938` n `20` status `thin_sample` deltaP `6.0976` edge `41.5766` maxDD `0.0`
- `risk_on_high->unknown_4h` score `28.435` n `2` status `thin_sample` deltaP `6.0976` edge `35.5031` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `28.435` n `2` status `thin_sample` deltaP `6.0976` edge `35.5031` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `23.8991` n `20` status `thin_sample` deltaP `45.3125` edge `2.6853` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
