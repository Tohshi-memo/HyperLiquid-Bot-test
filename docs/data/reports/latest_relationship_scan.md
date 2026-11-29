# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T00:52:28.517674+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `7802`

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
- `market_context_high->fx_4h` score `0.3386` n `72` status `ready` deltaP `8.9261` edge `0.0083` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.2283` n `72` status `ready` deltaP `7.0941` edge `0.004` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0747` n `72` status `ready` deltaP `2.6281` edge `0.0075` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.2313` n `72` status `ready` deltaP `5.7884` edge `-0.008` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.4465` n `72` status `ready` deltaP `-0.7485` edge `-0.0029` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.5248` n `72` status `ready` deltaP `3.2521` edge `0.0068` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.2275` n `72` status `ready` deltaP `-4.6158` edge `0.0009` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2968` n `72` status `ready` deltaP `-20.5454` edge `0.0003` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.5898` n `72` status `ready` deltaP `-15.4133` edge `-0.1538` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0515` n `72` status `ready` deltaP `-21.2737` edge `-0.021` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4006` n `72` status `ready` deltaP `-9.506` edge `-0.108` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.2047` n `72` status `ready` deltaP `-8.7229` edge `-0.2584` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-19.3304` n `72` status `ready` deltaP `-31.0637` edge `-0.6443` maxDD `-49.4247`
- `market_context_high->unknown_4h` score `-571.7188` n `72` status `ready` deltaP `3.3198` edge `-47.6587` maxDD `-0.2001`
- `market_context_high->unknown_1h` score `-1144.0939` n `72` status `ready` deltaP `1.4388` edge `-95.3391` maxDD `-0.2652`
- `news_risk_high->unknown_4h` score `335.5012` n `20` status `thin_sample` deltaP `6.0976` edge `41.897` maxDD `0.0`
- `risk_on_high->unknown_4h` score `28.6913` n `2` status `thin_sample` deltaP `6.0976` edge `35.8235` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `28.6913` n `2` status `thin_sample` deltaP `6.0976` edge `35.8235` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `23.4841` n `20` status `thin_sample` deltaP `43.5764` edge `2.645` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
