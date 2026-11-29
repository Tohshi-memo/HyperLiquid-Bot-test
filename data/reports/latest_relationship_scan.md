# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T07:22:28.938175+00:00`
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

- `market_context_high->equity_24h` score `4.1832` n `38` status `ready` deltaP `11.9335` edge `0.2881` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.4525` n `38` status `ready` deltaP `29.1118` edge `0.0192` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.7763` n `72` status `ready` deltaP `12.7994` edge `0.0015` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1984` n `72` status `ready` deltaP `7.2493` edge `0.0078` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.148` n `72` status `ready` deltaP `6.1959` edge `0.0033` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.088` n `72` status `ready` deltaP `2.3287` edge `0.0078` maxDD `-0.4347`
- `market_context_high->commodity_24h` score `-0.23` n `38` status `ready` deltaP `25.6761` edge `-0.045` maxDD `-10.1198`
- `market_context_high->equity_1h` score `-0.4113` n `72` status `ready` deltaP `3.3932` edge `-0.0151` maxDD `-2.1532`
- `market_context_high->index_24h` score `-0.4504` n `38` status `ready` deltaP `-0.1553` edge `0.0162` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.5002` n `72` status `ready` deltaP `-1.6467` edge `-0.0038` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.5968` n `72` status `ready` deltaP `2.3374` edge `0.0069` maxDD `-0.4441`
- `market_context_high->fx_24h` score `-0.7399` n `38` status `ready` deltaP `-1.1239` edge `-0.0138` maxDD `-0.8958`
- `market_context_high->crypto_major_1h` score `-1.328` n `72` status `ready` deltaP `-5.0649` edge `-0.009` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2146` n `72` status `ready` deltaP `-19.1734` edge `0.0017` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7437` n `72` status `ready` deltaP `-17.5474` edge `-0.1593` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1842` n `72` status `ready` deltaP `-22.7981` edge `-0.0219` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4174` n `72` status `ready` deltaP `-9.3563` edge `-0.1104` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.0729` n `72` status `ready` deltaP `-8.8754` edge `-0.2464` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.7065` n `38` status `ready` deltaP `-33.4886` edge `-0.6634` maxDD `-36.7777`
- `market_context_high->crypto_alt_4h` score `-18.9266` n `72` status `ready` deltaP `-29.6917` edge `-0.6198` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
