# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T11:22:35.146205+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6819`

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

- `market_context_high->unknown_4h` score `261.9753` n `116` status `ready` deltaP `1.4771` edge `21.8281` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.868` n `116` status `ready` deltaP `17.1636` edge `1.527` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5311` n `116` status `ready` deltaP `37.7455` edge `0.2183` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2855` n `116` status `ready` deltaP `10.8358` edge `0.2212` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.9997` n `116` status `ready` deltaP `17.3675` edge `0.6177` maxDD `-24.836`
- `market_context_high->index_24h` score `0.5811` n `116` status `ready` deltaP `9.2733` edge `0.0393` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5118` n `116` status `ready` deltaP `13.6744` edge `0.0028` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1179` n `116` status `ready` deltaP `21.8272` edge `0.0493` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.044` n `116` status `ready` deltaP `10.9703` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3032` n `116` status `ready` deltaP `2.3952` edge `0.0013` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.622` n `116` status `ready` deltaP `-4.0419` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6488` n `116` status `ready` deltaP `1.7912` edge `0.1037` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8073` n `116` status `ready` deltaP `-5.1724` edge `-0.0063` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8784` n `116` status `ready` deltaP `-2.4653` edge `0.0384` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.036` n `116` status `ready` deltaP `-3.1385` edge `-0.0191` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.2011` n `116` status `ready` deltaP `-2.0448` edge `0.0628` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9272` n `116` status `ready` deltaP `-12.3423` edge `0.01` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1353` n `116` status `ready` deltaP `-5.1415` edge `0.016` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.3315` n `116` status `ready` deltaP `-13.4987` edge `-0.0111` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.0345` n `116` status `ready` deltaP `0.6166` edge `-0.1571` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
