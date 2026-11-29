# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T12:22:27.086364+00:00`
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

- `market_context_high->equity_24h` score `0.9365` n `58` status `ready` deltaP `12.9909` edge `0.0111` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3472` n `58` status `ready` deltaP `28.556` edge `0.0098` maxDD `-10.1198`
- `market_context_high->fx_1h` score `0.2548` n `87` status `ready` deltaP `8.0701` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.2052` n `58` status `ready` deltaP `9.5366` edge `0.0031` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.1627` n `58` status `ready` deltaP `10.7339` edge `-0.0053` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0375` n `77` status `ready` deltaP `5.3869` edge `0.0068` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3411` n `87` status `ready` deltaP `-0.5747` edge `0.0072` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3652` n `87` status `ready` deltaP `1.4729` edge `-0.0008` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.4645` n `77` status `ready` deltaP `1.2592` edge `0.0052` maxDD `-0.5181`
- `market_context_high->index_1h` score `-0.6368` n `87` status `ready` deltaP `-3.7718` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.6505` n `58` status `ready` deltaP `4.5678` edge `-0.0288` maxDD `-1.1373`
- `market_context_high->equity_1h` score `-1.0144` n `87` status `ready` deltaP `-0.7192` edge `-0.0322` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2087` n `87` status `ready` deltaP `-6.4715` edge `-0.0412` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.2246` n `77` status `ready` deltaP `-19.6053` edge `0.0033` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.5614` n `77` status `ready` deltaP `-15.6181` edge `-0.1488` maxDD `-6.9605`
- `market_context_high->index_4h` score `-3.9429` n `77` status `ready` deltaP `-20.0507` edge `-0.0201` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.3581` n `87` status `ready` deltaP `-9.8768` edge `-0.1243` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-9.0855` n `77` status `ready` deltaP `-8.6118` edge `-0.2226` maxDD `-24.836`
- `market_context_high->crypto_alt_4h` score `-18.6222` n `77` status `ready` deltaP `-27.7083` edge `-0.5678` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-23.6432` n `58` status `ready` deltaP `-36.3685` edge `-0.7479` maxDD `-61.3929`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
