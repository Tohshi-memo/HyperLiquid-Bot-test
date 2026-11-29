# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T11:22:27.903601+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9059`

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

- `market_context_high->equity_24h` score `1.0503` n `54` status `ready` deltaP `11.4584` edge `0.0308` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.3528` n `54` status `ready` deltaP `12.6737` edge `0.0011` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2947` n `85` status `ready` deltaP `8.8235` edge `0.0011` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.2838` n `54` status `ready` deltaP `28.3564` edge `0.003` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.1433` n `73` status `ready` deltaP `6.6196` edge `0.0074` maxDD `-0.1673`
- `market_context_high->index_24h` score `0.0485` n `54` status `ready` deltaP `9.2014` edge `-0.0046` maxDD `-0.2158`
- `market_context_high->metal_24h` score `-0.2171` n `54` status `ready` deltaP `8.8541` edge `-0.0218` maxDD `-0.8717`
- `market_context_high->metal_4h` score `-0.3158` n `73` status `ready` deltaP `3.4247` edge `0.0089` maxDD `-0.4441`
- `market_context_high->commodity_1h` score `-0.3843` n `85` status `ready` deltaP `-1.3156` edge `0.0066` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.4078` n `85` status `ready` deltaP `0.7591` edge `-0.0015` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6891` n `85` status `ready` deltaP `-4.7164` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.087` n `85` status `ready` deltaP `-1.379` edge `-0.0371` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1529` n `73` status `ready` deltaP `-18.182` edge `0.003` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.39` n `85` status `ready` deltaP `-7.198` edge `-0.0596` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-3.5618` n `73` status `ready` deltaP `-16.0604` edge `-0.1459` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0546` n `73` status `ready` deltaP `-21.3874` edge `-0.0205` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.5729` n `85` status `ready` deltaP `-10.9423` edge `-0.1351` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-8.6869` n `73` status `ready` deltaP `-8.2839` edge `-0.2173` maxDD `-22.7773`
- `market_context_high->crypto_alt_4h` score `-18.5225` n `73` status `ready` deltaP `-28.0717` edge `-0.583` maxDD `-50.5381`
- `market_context_high->crypto_major_24h` score `-23.2178` n `54` status `ready` deltaP `-36.1689` edge `-0.7688` maxDD `-58.3243`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
