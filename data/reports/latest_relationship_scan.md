# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T18:52:29.150769+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9090`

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

- `market_context_high->equity_24h` score `4.5204` n `71` status `ready` deltaP `16.7792` edge `0.2845` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.7704` n `71` status `ready` deltaP `14.175` edge `0.0224` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.5415` n `71` status `ready` deltaP `15.0577` edge `0.0094` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2618` n `87` status `ready` deltaP `8.2198` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1134` n `87` status `ready` deltaP `6.3218` edge `0.0069` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0082` n `71` status `ready` deltaP `26.2519` edge `-0.0204` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.3902` n `87` status `ready` deltaP `-1.4729` edge `0.0069` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.4088` n `87` status `ready` deltaP `0.7244` edge `-0.0014` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.5938` n `71` status `ready` deltaP `5.6264` edge `-0.0089` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.6641` n `87` status `ready` deltaP `-4.2209` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6925` n `87` status `ready` deltaP `1.5016` edge `0.0059` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1204` n `87` status `ready` deltaP `-1.7671` edge `-0.0388` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1678` n `87` status `ready` deltaP `-13.9683` edge `-0.01` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3763` n `87` status `ready` deltaP `-7.5194` edge `-0.0557` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4509` n `87` status `ready` deltaP `-23.6578` edge `0.0013` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9863` n `87` status `ready` deltaP `-8.9133` edge `-0.0691` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.2928` n `87` status `ready` deltaP `-2.6756` edge `-0.0554` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.701` n `87` status `ready` deltaP `-11.8229` edge `-0.1399` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.9681` n `87` status `ready` deltaP `-20.9016` edge `-0.392` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-17.7269` n `71` status `ready` deltaP `-23.973` edge `-0.3001` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
