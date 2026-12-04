# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T10:52:26.994041+00:00`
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

- `market_context_high->unknown_4h` score `261.9235` n `116` status `ready` deltaP `1.3247` edge `21.8248` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.9753` n `116` status `ready` deltaP `17.3372` edge `1.5396` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5311` n `116` status `ready` deltaP `37.7455` edge `0.2183` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2855` n `116` status `ready` deltaP `10.8358` edge `0.2212` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `2.0566` n `116` status `ready` deltaP `17.3675` edge `0.625` maxDD `-24.836`
- `market_context_high->index_24h` score `0.5624` n `116` status `ready` deltaP `9.0996` edge `0.0389` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5041` n `116` status `ready` deltaP `13.5247` edge `0.0028` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1187` n `116` status `ready` deltaP `21.8272` edge `0.0494` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0361` n `116` status `ready` deltaP `10.8179` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2869` n `116` status `ready` deltaP `2.6946` edge `0.0014` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6041` n `116` status `ready` deltaP `-3.7425` edge `-0.0013` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6231` n `116` status `ready` deltaP `2.0906` edge `0.105` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7871` n `116` status `ready` deltaP `-4.873` edge `-0.0057` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8784` n `116` status `ready` deltaP `-2.4653` edge `0.0384` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9978` n `116` status `ready` deltaP `-2.8391` edge `-0.0162` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1119` n `116` status `ready` deltaP `-1.7399` edge `0.0722` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9059` n `116` status `ready` deltaP `-12.0374` edge `0.0107` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1338` n `116` status `ready` deltaP `-5.1415` edge `0.0162` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.2819` n `116` status `ready` deltaP `-13.1939` edge `-0.009` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.0597` n `116` status `ready` deltaP `0.6166` edge `-0.1592` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
