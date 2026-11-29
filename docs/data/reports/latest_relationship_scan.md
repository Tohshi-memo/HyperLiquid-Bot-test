# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T06:07:28.343865+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8228`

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

- `market_context_high->equity_24h` score `4.7813` n `33` status `ready` deltaP `8.7437` edge `0.3592` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.492` n `33` status `ready` deltaP `28.3144` edge `0.0278` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.8015` n `72` status `ready` deltaP `13.0988` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.213` n `72` status `ready` deltaP `7.4017` edge `0.008` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1336` n `72` status `ready` deltaP `6.0462` edge `0.0031` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0965` n `72` status `ready` deltaP `2.179` edge `0.0077` maxDD `-0.4347`
- `market_context_high->fx_24h` score `-0.378` n `33` status `ready` deltaP `1.5309` edge `-0.0183` maxDD `-0.8958`
- `market_context_high->equity_1h` score `-0.3887` n `72` status `ready` deltaP `3.6926` edge `-0.0142` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.5158` n `72` status `ready` deltaP `-1.9461` edge `-0.0038` maxDD `-0.2813`
- `market_context_high->commodity_24h` score `-0.5866` n `33` status `ready` deltaP `23.7532` edge `-0.0779` maxDD `-10.1198`
- `market_context_high->metal_4h` score `-0.6332` n `72` status `ready` deltaP `2.0326` edge `0.0059` maxDD `-0.4441`
- `market_context_high->index_24h` score `-0.7732` n `33` status `ready` deltaP `-4.94` edge `0.0212` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.3483` n `72` status `ready` deltaP `-5.3643` edge `-0.0096` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2589` n `72` status `ready` deltaP `-19.9356` edge `0.0011` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7834` n `72` status `ready` deltaP `-17.5474` edge `-0.1644` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1902` n `72` status `ready` deltaP `-22.7981` edge `-0.0224` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.463` n `72` status `ready` deltaP `-9.6557` edge `-0.1122` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.2649` n `72` status `ready` deltaP `-8.8754` edge `-0.2624` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.5398` n `33` status `ready` deltaP `-31.5657` edge `-0.7171` maxDD `-34.0626`
- `market_context_high->crypto_alt_4h` score `-19.188` n `72` status `ready` deltaP `-30.4539` edge `-0.6365` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
