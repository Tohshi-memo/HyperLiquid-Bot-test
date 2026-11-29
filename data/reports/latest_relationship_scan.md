# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T07:52:28.193982+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8578`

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

- `market_context_high->equity_24h` score `3.9075` n `40` status `ready` deltaP `12.9861` edge `0.2581` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.4304` n `40` status `ready` deltaP `29.375` edge `0.0156` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.7643` n `72` status `ready` deltaP `12.6497` edge `0.0015` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.185` n `72` status `ready` deltaP `7.0968` edge `0.0077` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1743` n `72` status `ready` deltaP `6.4953` edge `0.0035` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0786` n `72` status `ready` deltaP `2.4784` edge `0.008` maxDD `-0.4347`
- `market_context_high->commodity_24h` score `-0.1237` n `40` status `ready` deltaP `26.25` edge `-0.0352` maxDD `-10.1198`
- `market_context_high->index_24h` score `-0.3481` n `40` status `ready` deltaP `1.4236` edge `0.0142` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-0.391` n `72` status `ready` deltaP `3.5429` edge `-0.0135` maxDD `-2.1532`
- `market_context_high->fx_24h` score `-0.4807` n `40` status `ready` deltaP `1.7708` edge `-0.0115` maxDD `-0.8958`
- `market_context_high->index_1h` score `-0.4916` n `72` status `ready` deltaP `-1.497` edge `-0.0037` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.5798` n `72` status `ready` deltaP `2.4899` edge `0.0073` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.2906` n `72` status `ready` deltaP `-4.9152` edge `-0.0052` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.1964` n `72` status `ready` deltaP `-18.8685` edge `0.002` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7203` n `72` status `ready` deltaP `-17.5474` edge `-0.1563` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1818` n `72` status `ready` deltaP `-22.7981` edge `-0.0217` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.3443` n `72` status `ready` deltaP `-9.0569` edge `-0.1063` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-8.9997` n `72` status `ready` deltaP `-8.8754` edge `-0.2403` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.7899` n `40` status `ready` deltaP `-34.0625` edge `-0.6443` maxDD `-37.8885`
- `market_context_high->crypto_alt_4h` score `-18.8134` n `72` status `ready` deltaP `-29.3868` edge `-0.6124` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
