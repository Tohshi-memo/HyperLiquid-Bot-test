# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T07:07:35.711540+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7332`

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

- `market_context_high->unknown_4h` score `218.5265` n `116` status `ready` deltaP `0.2576` edge `18.2155` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.17` n `116` status `ready` deltaP `17.5108` edge `1.5634` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5695` n `116` status `ready` deltaP `37.7455` edge `0.2215` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.8209` n `116` status `ready` deltaP `10.4885` edge `0.1848` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.8387` n `116` status `ready` deltaP `17.0626` edge `0.5991` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5126` n `116` status `ready` deltaP `13.6744` edge `0.0029` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.3033` n `116` status `ready` deltaP `7.0163` edge `0.0312` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1492` n `116` status `ready` deltaP `22.1744` edge `0.051` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0922` n `116` status `ready` deltaP `11.7325` edge `0.0046` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2993` n `116` status `ready` deltaP `2.5449` edge `0.0008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5956` n `116` status `ready` deltaP `-3.5928` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7104` n `116` status `ready` deltaP `1.4918` edge `0.0978` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7598` n `116` status `ready` deltaP `-4.4239` edge `-0.0052` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.862` n `116` status `ready` deltaP `-2.4653` edge `0.0405` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9892` n `116` status `ready` deltaP `-2.6894` edge `-0.0161` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0944` n `116` status `ready` deltaP `-1.2826` edge `0.0714` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8797` n `116` status `ready` deltaP `-11.4277` edge `0.01` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1673` n `116` status `ready` deltaP `-5.2912` edge `0.0129` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.2127` n `116` status `ready` deltaP `-12.5841` edge `-0.0073` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.2001` n `116` status `ready` deltaP `0.6166` edge `-0.1709` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
