# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T18:37:37.602875+00:00`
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

- `market_context_high->equity_24h` score `4.2659` n `70` status `ready` deltaP `16.5377` edge `0.2649` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.7223` n `70` status `ready` deltaP `13.9335` edge `0.02` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.5178` n `70` status `ready` deltaP `14.6478` edge `0.0091` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2618` n `87` status `ready` deltaP `8.2198` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0989` n `87` status `ready` deltaP `6.1694` edge `0.0067` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0018` n `70` status `ready` deltaP `26.2847` edge `-0.0198` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.3894` n `87` status `ready` deltaP `-1.4729` edge `0.007` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.4003` n `87` status `ready` deltaP `0.8741` edge `-0.0013` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.6272` n `70` status `ready` deltaP `5.1637` edge `-0.0101` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.6555` n `87` status `ready` deltaP `-4.0712` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6779` n `87` status `ready` deltaP `1.6541` edge `0.0061` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1111` n `87` status `ready` deltaP `-1.6174` edge `-0.0386` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1591` n `87` status `ready` deltaP `-13.8158` edge `-0.0099` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3592` n `87` status `ready` deltaP `-7.3697` edge `-0.0545` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4414` n `87` status `ready` deltaP `-23.5054` edge `0.0015` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9633` n `87` status `ready` deltaP `-8.7608` edge `-0.0682` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.2677` n `87` status `ready` deltaP `-2.5231` edge `-0.0532` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6938` n `87` status `ready` deltaP `-11.8229` edge `-0.1393` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.9367` n `87` status `ready` deltaP `-20.7492` edge `-0.3904` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-18.277` n `70` status `ready` deltaP `-25.0596` edge `-0.3387` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
