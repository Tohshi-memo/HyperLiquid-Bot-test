# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T17:37:32.767369+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7370`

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

- `market_context_high->unknown_4h` score `246.9437` n `116` status `ready` deltaP `0.2576` edge `20.5836` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.8167` n `116` status `ready` deltaP `37.7455` edge `0.2421` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `1.9192` n `116` status `ready` deltaP `13.6914` edge `1.1721` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.638` n `116` status `ready` deltaP `8.7524` edge `0.0978` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `0.9249` n `116` status `ready` deltaP `13.709` edge `0.5043` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4908` n `116` status `ready` deltaP `13.2253` edge `0.0031` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1671` n `116` status `ready` deltaP `22.1744` edge `0.0533` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1286` n `116` status `ready` deltaP `12.3423` edge `0.0052` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0826` n `116` status `ready` deltaP `4.4121` edge `0.0164` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4691` n `116` status `ready` deltaP `-0.1497` edge `-0.003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7474` n `116` status `ready` deltaP `-5.8383` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0294` n `116` status `ready` deltaP `-7.5676` edge `-0.0188` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0806` n `116` status `ready` deltaP `-1.2028` edge `0.0683` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.0909` n `116` status `ready` deltaP `-5.6666` edge `0.0325` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.4873` n `116` status `ready` deltaP `-5.6834` edge `-0.06` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.08` n `116` status `ready` deltaP `-13.1045` edge `-0.0045` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3429` n `116` status `ready` deltaP `-3.7216` edge `-0.0724` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.4518` n `116` status `ready` deltaP `-7.6864` edge `-0.0076` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.2623` n `116` status `ready` deltaP `-17.9195` edge `-0.0592` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9007` n `116` status `ready` deltaP `-1.4667` edge `-0.2154` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
