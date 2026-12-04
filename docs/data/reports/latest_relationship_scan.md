# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T11:52:29.056504+00:00`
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

- `market_context_high->unknown_4h` score `264.9549` n `116` status `ready` deltaP `1.4771` edge `22.0764` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.7568` n `116` status `ready` deltaP `16.99` edge `1.5139` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5275` n `116` status `ready` deltaP `37.7455` edge `0.218` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2668` n `116` status `ready` deltaP `10.6621` edge `0.2208` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.9575` n `116` status `ready` deltaP `17.3675` edge `0.6123` maxDD `-24.836`
- `market_context_high->index_24h` score `0.5998` n `116` status `ready` deltaP `9.4469` edge `0.0397` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5118` n `116` status `ready` deltaP `13.6744` edge `0.0028` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1171` n `116` status `ready` deltaP `21.8272` edge `0.0492` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.044` n `116` status `ready` deltaP `10.9703` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3141` n `116` status `ready` deltaP `2.2455` edge `0.0009` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6384` n `116` status `ready` deltaP `-4.3413` edge `-0.0017` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6488` n `116` status `ready` deltaP `1.7912` edge `0.1037` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8276` n `116` status `ready` deltaP `-5.4718` edge `-0.0069` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8784` n `116` status `ready` deltaP `-2.4653` edge `0.0384` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0601` n `116` status `ready` deltaP `-3.4379` edge `-0.0202` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.2692` n `116` status `ready` deltaP `-2.3496` edge `0.0561` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9478` n `116` status `ready` deltaP `-12.6472` edge `0.0094` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1026` n `116` status `ready` deltaP `-4.8421` edge `0.0182` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.3835` n `116` status `ready` deltaP `-13.8036` edge `-0.0134` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.0117` n `116` status `ready` deltaP `0.6166` edge `-0.1552` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
