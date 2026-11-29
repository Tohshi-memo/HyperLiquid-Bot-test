# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T08:52:26.277933+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8658`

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

- `market_context_high->equity_24h` score `3.2045` n `44` status `ready` deltaP `14.8043` edge `0.1874` maxDD `-0.1909`
- `market_context_high->metal_24h` score `1.7822` n `44` status `ready` deltaP `23.5322` edge `0.0053` maxDD `-0.0933`
- `market_context_high->fx_1h` score `0.7549` n `75` status `ready` deltaP `12.517` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1351` n `72` status `ready` deltaP `6.4871` edge `0.0076` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `0.0352` n `44` status `ready` deltaP `27.1465` edge `-0.0208` maxDD `-10.1198`
- `market_context_high->metal_1h` score `0.0081` n `75` status `ready` deltaP `4.8164` edge `0.0012` maxDD `-0.2485`
- `market_context_high->fx_24h` score `-0.0267` n `44` status `ready` deltaP `6.7708` edge `-0.007` maxDD `-0.8958`
- `market_context_high->commodity_1h` score `-0.1907` n `75` status `ready` deltaP `0.517` edge `0.0067` maxDD `-0.4347`
- `market_context_high->index_24h` score `-0.1983` n `44` status `ready` deltaP `4.1509` edge `0.0085` maxDD `-0.2158`
- `market_context_high->metal_4h` score `-0.5178` n `72` status `ready` deltaP `3.0996` edge `0.0084` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.5809` n `75` status `ready` deltaP `-3.0479` edge `-0.0048` maxDD `-0.2813`
- `market_context_high->equity_1h` score `-0.6187` n `75` status `ready` deltaP `1.6587` edge `-0.027` maxDD `-2.4037`
- `market_context_high->crypto_major_1h` score `-1.8549` n `75` status `ready` deltaP `-6.2994` edge `-0.0422` maxDD `-9.6222`
- `market_context_high->commodity_4h` score `-2.1616` n `72` status `ready` deltaP `-18.2588` edge `0.0024` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.6481` n `72` status `ready` deltaP `-17.0901` edge `-0.1501` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1527` n `72` status `ready` deltaP `-22.4932` edge `-0.0213` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.896` n `75` status `ready` deltaP `-10.1078` edge `-0.1252` maxDD `-13.5667`
- `market_context_high->crypto_major_4h` score `-8.8203` n `72` status `ready` deltaP `-8.418` edge `-0.2284` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.6207` n `72` status `ready` deltaP `-28.7771` edge `-0.6004` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-19.1009` n `44` status `ready` deltaP `-34.959` edge `-0.6694` maxDD `-42.8094`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
