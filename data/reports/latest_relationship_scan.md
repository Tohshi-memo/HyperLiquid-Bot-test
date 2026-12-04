# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T11:07:33.729615+00:00`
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

- `market_context_high->unknown_4h` score `261.9993` n `116` status `ready` deltaP `1.4771` edge `21.8301` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.9277` n `116` status `ready` deltaP `17.3372` edge `1.5335` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5311` n `116` status `ready` deltaP `37.7455` edge `0.2183` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2855` n `116` status `ready` deltaP `10.8358` edge `0.2212` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `2.0332` n `116` status `ready` deltaP `17.3675` edge `0.622` maxDD `-24.836`
- `market_context_high->index_24h` score `0.5648` n `116` status `ready` deltaP `9.0996` edge `0.0391` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5118` n `116` status `ready` deltaP `13.6744` edge `0.0028` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1187` n `116` status `ready` deltaP `21.8272` edge `0.0494` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.044` n `116` status `ready` deltaP `10.9703` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2947` n `116` status `ready` deltaP `2.5449` edge `0.0014` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6127` n `116` status `ready` deltaP `-3.8922` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6403` n `116` status `ready` deltaP `1.9409` edge `0.1038` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7964` n `116` status `ready` deltaP `-5.0227` edge `-0.0059` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8768` n `116` status `ready` deltaP `-2.4653` edge `0.0386` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0188` n `116` status `ready` deltaP `-2.9888` edge `-0.0179` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1542` n `116` status `ready` deltaP `-1.8923` edge `0.0678` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9162` n `116` status `ready` deltaP `-12.1899` edge `0.0104` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.147` n `116` status `ready` deltaP `-5.2912` edge `0.0155` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.3049` n `116` status `ready` deltaP `-13.3463` edge `-0.0099` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.0465` n `116` status `ready` deltaP `0.6166` edge `-0.1581` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
