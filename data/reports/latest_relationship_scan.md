# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T22:37:30.616237+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7322`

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

- `market_context_high->unknown_4h` score `230.8061` n `116` status `ready` deltaP `0.2576` edge `19.2388` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7687` n `116` status `ready` deltaP `37.7455` edge `0.2381` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `3.6132` n `116` status `ready` deltaP `15.4275` edge `1.3777` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9884` n `116` status `ready` deltaP `8.7524` edge `0.127` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.002` n `116` status `ready` deltaP `13.5565` edge `0.5152` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4986` n `116` status `ready` deltaP `13.375` edge `0.0031` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1734` n `116` status `ready` deltaP `22.1744` edge `0.0541` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1309` n `116` status `ready` deltaP `12.3423` edge `0.0055` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.043` n `116` status `ready` deltaP `4.4121` edge `0.0197` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4434` n `116` status `ready` deltaP `0.1497` edge `-0.0017` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7241` n `116` status `ready` deltaP `-5.3892` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-1.0119` n `116` status `ready` deltaP `-4.447` edge `0.0345` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-1.0185` n `116` status `ready` deltaP `-7.4179` edge `-0.0184` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0924` n `116` status `ready` deltaP `-0.7537` edge `0.0638` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.4429` n `116` status `ready` deltaP `-5.0846` edge `-0.0583` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0957` n `116` status `ready` deltaP `-13.2569` edge `-0.0055` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4131` n `116` status `ready` deltaP `-3.7216` edge `-0.0814` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.4658` n `116` status `ready` deltaP `-7.387` edge `-0.0114` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.157` n `116` status `ready` deltaP `-17.1573` edge `-0.0555` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.7303` n `116` status `ready` deltaP `-1.4667` edge `-0.2012` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
