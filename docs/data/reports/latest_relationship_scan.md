# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T08:07:28.140067+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8582`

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

- `market_context_high->equity_24h` score `3.7701` n `41` status `ready` deltaP `13.4739` edge `0.2434` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.421` n `41` status `ready` deltaP `29.497` edge `0.014` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.7524` n `72` status `ready` deltaP `12.5` edge `0.0015` maxDD `-0.1042`
- `market_context_high->metal_1h` score `0.1863` n `72` status `ready` deltaP `6.645` edge `0.0035` maxDD `-0.2485`
- `market_context_high->fx_4h` score `0.1729` n `72` status `ready` deltaP `6.9444` edge `0.0077` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.0708` n `72` status `ready` deltaP `2.6281` edge `0.008` maxDD `-0.4347`
- `market_context_high->commodity_24h` score `-0.0763` n `41` status `ready` deltaP `26.5032` edge `-0.0308` maxDD `-10.1198`
- `market_context_high->index_24h` score `-0.3063` n `41` status `ready` deltaP `2.1553` edge `0.0128` maxDD `-0.2158`
- `market_context_high->fx_24h` score `-0.359` n `41` status `ready` deltaP `3.1123` edge `-0.0103` maxDD `-0.8958`
- `market_context_high->equity_1h` score `-0.3754` n `72` status `ready` deltaP `3.6926` edge `-0.0125` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.4831` n `72` status `ready` deltaP `-1.3473` edge `-0.0036` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.564` n `72` status `ready` deltaP `2.6423` edge `0.0076` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.2727` n `72` status `ready` deltaP `-4.7655` edge `-0.0039` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.1877` n `72` status `ready` deltaP `-18.7161` edge `0.0021` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.707` n `72` status `ready` deltaP `-17.5474` edge `-0.1546` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1794` n `72` status `ready` deltaP `-22.7981` edge `-0.0215` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.3179` n `72` status `ready` deltaP `-8.9072` edge `-0.1051` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-8.9625` n `72` status `ready` deltaP `-8.8754` edge `-0.2372` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.8885` n `41` status `ready` deltaP `-34.3157` edge `-0.6381` maxDD `-38.5736`
- `market_context_high->crypto_alt_4h` score `-18.7617` n `72` status `ready` deltaP `-29.2344` edge `-0.6091` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
