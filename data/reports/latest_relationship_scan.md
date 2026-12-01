# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T17:37:37.793732+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7856`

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

- `market_context_high->unknown_4h` score `117.3716` n `116` status `ready` deltaP `0.41` edge `9.7849` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.7411` n `93` status `ready` deltaP `27.201` edge `0.0561` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4433` n `116` status `ready` deltaP `12.4768` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0983` n `116` status `ready` deltaP `8.6838` edge `0.0005` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5992` n `116` status `ready` deltaP `-2.0958` edge `-0.0067` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6252` n `116` status `ready` deltaP `-3.7425` edge `-0.004` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8962` n `116` status `ready` deltaP `-5.9209` edge `-0.0127` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9373` n `116` status `ready` deltaP `9.5931` edge `0.293` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.9401` n `93` status `ready` deltaP `8.2158` edge `0.0044` maxDD `-5.0429`
- `market_context_high->index_24h` score `-1.1527` n `93` status `ready` deltaP `-0.924` edge `-0.0372` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2568` n `116` status `ready` deltaP `-3.025` edge `-0.0479` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.526` n `116` status `ready` deltaP `-11.1544` edge `0.0133` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6231` n `116` status `ready` deltaP `-5.095` edge `0.0247` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8372` n `116` status `ready` deltaP `-9.1411` edge `0.0002` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0464` n `116` status `ready` deltaP `-2.5021` edge `-0.042` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4412` n `116` status `ready` deltaP `-11.0597` edge `-0.0365` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8073` n `116` status `ready` deltaP `-8.7343` edge `-0.0462` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.2359` n `93` status `ready` deltaP `-11.2063` edge `-0.2869` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.8899` n `116` status `ready` deltaP `-4.3103` edge `-0.058` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.9699` n `93` status `ready` deltaP `1.6801` edge `-0.6557` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
