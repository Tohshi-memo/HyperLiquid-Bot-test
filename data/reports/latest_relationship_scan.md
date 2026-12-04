# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T12:22:26.879971+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6771`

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

- `market_context_high->unknown_4h` score `264.9873` n `116` status `ready` deltaP `1.4771` edge `22.0791` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.6061` n `116` status `ready` deltaP `16.6427` edge `1.4969` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5347` n `116` status `ready` deltaP `37.7455` edge `0.2186` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.262` n `116` status `ready` deltaP `10.6621` edge `0.2204` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.8857` n `116` status `ready` deltaP `17.2151` edge `0.6041` maxDD `-24.836`
- `market_context_high->index_24h` score `0.6336` n `116` status `ready` deltaP `9.7941` edge `0.0402` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5041` n `116` status `ready` deltaP `13.5247` edge `0.0028` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1155` n `116` status `ready` deltaP `21.8272` edge `0.049` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.044` n `116` status `ready` deltaP `10.9703` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3126` n `116` status `ready` deltaP `2.2455` edge `0.0011` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6376` n `116` status `ready` deltaP `-4.3413` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6792` n `116` status `ready` deltaP `1.4918` edge `0.1018` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8385` n `116` status `ready` deltaP `-5.6215` edge `-0.0073` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8776` n `116` status `ready` deltaP `-2.4653` edge `0.0385` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0554` n `116` status `ready` deltaP `-3.4379` edge `-0.0196` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.3202` n `116` status `ready` deltaP `-2.6545` edge `0.0516` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.958` n `116` status `ready` deltaP `-12.7996` edge `0.0091` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1174` n `116` status `ready` deltaP `-4.9918` edge `0.0173` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.4319` n `116` status `ready` deltaP `-14.1085` edge `-0.0154` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.9853` n `116` status `ready` deltaP `0.6166` edge `-0.153` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
