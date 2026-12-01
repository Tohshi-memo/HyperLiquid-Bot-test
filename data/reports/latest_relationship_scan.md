# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T15:37:30.810871+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8072`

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

- `market_context_high->unknown_4h` score `75.8744` n `116` status `ready` deltaP `0.41` edge `6.3268` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.6951` n `92` status `ready` deltaP `27.0607` edge `0.0532` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4278` n `116` status `ready` deltaP `12.1774` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1173` n `116` status `ready` deltaP `8.3789` edge `0.0001` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.6353` n `116` status `ready` deltaP `-3.8922` edge `-0.0043` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6397` n `116` status `ready` deltaP `-2.5449` edge `-0.0089` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.8975` n `92` status `ready` deltaP `9.0203` edge `0.0045` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9063` n `116` status `ready` deltaP `-6.0706` edge `-0.013` maxDD `-1.0176`
- `market_context_high->index_24h` score `-0.9484` n `92` status `ready` deltaP `0.3246` edge `-0.0285` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.0337` n `116` status `ready` deltaP `8.9834` edge `0.2847` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2482` n `116` status `ready` deltaP `-3.025` edge `-0.0468` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4753` n `116` status `ready` deltaP `-11.1544` edge `0.0198` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6808` n `116` status `ready` deltaP `-5.5441` edge `0.0203` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8396` n `116` status `ready` deltaP `-9.1411` edge `-0.0001` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0072` n `116` status `ready` deltaP `-2.3496` edge `-0.038` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.5038` n `116` status `ready` deltaP `-11.2122` edge `-0.0407` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8479` n `116` status `ready` deltaP `-9.0337` edge `-0.0494` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.1268` n `92` status `ready` deltaP `-10.9677` edge `-0.2745` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-6.8489` n `92` status `ready` deltaP `2.9287` edge `-0.5706` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8765` n `116` status `ready` deltaP `-4.1579` edge `-0.0573` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
