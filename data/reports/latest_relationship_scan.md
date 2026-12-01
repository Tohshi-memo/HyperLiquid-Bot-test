# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T18:37:49.183906+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7848`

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

- `market_context_high->unknown_4h` score `146.0696` n `116` status `ready` deltaP `0.41` edge `12.1764` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `2.2145` n `97` status `ready` deltaP `27.7331` edge `0.092` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4106` n `116` status `ready` deltaP `11.878` edge `0.0018` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1244` n `116` status `ready` deltaP `8.2264` edge `0.0002` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.568` n `116` status `ready` deltaP `-1.6467` edge `-0.0057` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6252` n `116` status `ready` deltaP `-3.7425` edge `-0.004` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.8129` n `97` status `ready` deltaP `9.9119` edge `0.0094` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.8962` n `116` status `ready` deltaP `-5.9209` edge `-0.0127` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9468` n `116` status `ready` deltaP `9.4407` edge `0.2928` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1765` n `97` status `ready` deltaP `-1.0864` edge `-0.0381` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2529` n `116` status `ready` deltaP `-3.025` edge `-0.0474` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5394` n `116` status `ready` deltaP `-11.3068` edge `0.0126` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6286` n `116` status `ready` deltaP `-5.095` edge `0.024` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8752` n `116` status `ready` deltaP `-9.7508` edge `-0.0006` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1379` n `116` status `ready` deltaP `-2.807` edge `-0.0517` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4` n `116` status `ready` deltaP `-10.7548` edge `-0.0351` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8486` n `116` status `ready` deltaP `-9.3331` edge `-0.0475` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.3843` n `97` status `ready` deltaP `-13.6007` edge `-0.2882` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-6.9786` n `116` status `ready` deltaP `-4.9201` edge `-0.0653` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.6289` n `97` status `ready` deltaP `1.5178` edge `-0.6262` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
