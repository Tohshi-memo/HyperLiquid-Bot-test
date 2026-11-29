# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T06:37:23.634075+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8576`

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

- `market_context_high->equity_24h` score `4.5393` n `35` status `ready` deltaP `10.129` edge `0.3298` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.4885` n `35` status `ready` deltaP `28.6607` edge `0.0252` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.8015` n `72` status `ready` deltaP `13.0988` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.2118` n `72` status `ready` deltaP `7.4017` edge `0.0079` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1216` n `72` status `ready` deltaP `5.8965` edge `0.0031` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0965` n `72` status `ready` deltaP `2.179` edge `0.0077` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.4105` n `72` status `ready` deltaP `3.3932` edge `-0.015` maxDD `-2.1532`
- `market_context_high->commodity_24h` score `-0.427` n `35` status `ready` deltaP `24.6181` edge `-0.0632` maxDD `-10.1198`
- `market_context_high->index_1h` score `-0.5158` n `72` status `ready` deltaP `-1.9461` edge `-0.0038` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6296` n `72` status `ready` deltaP `2.0326` edge `0.0062` maxDD `-0.4441`
- `market_context_high->index_24h` score `-0.6345` n `35` status `ready` deltaP `-2.8621` edge `0.0189` maxDD `-0.2158`
- `market_context_high->fx_24h` score `-0.7423` n `35` status `ready` deltaP `-0.7193` edge `-0.0167` maxDD `-0.8958`
- `market_context_high->crypto_major_1h` score `-1.3615` n `72` status `ready` deltaP `-5.514` edge `-0.0103` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2415` n `72` status `ready` deltaP `-19.6307` edge `0.0013` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7694` n `72` status `ready` deltaP `-17.5474` edge `-0.1626` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1878` n `72` status `ready` deltaP `-22.7981` edge `-0.0222` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4618` n `72` status `ready` deltaP `-9.6557` edge `-0.1121` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.1881` n `72` status `ready` deltaP `-8.8754` edge `-0.256` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.624` n `35` status `ready` deltaP `-32.4306` edge `-0.6958` maxDD `-35.1996`
- `market_context_high->crypto_alt_4h` score `-19.0892` n `72` status `ready` deltaP `-30.149` edge `-0.6303` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
