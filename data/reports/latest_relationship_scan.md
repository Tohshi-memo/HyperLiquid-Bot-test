# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T15:07:28.215235+00:00`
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

- `market_context_high->unknown_4h` score `62.9288` n `116` status `ready` deltaP `0.41` edge `5.248` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.7155` n `92` status `ready` deltaP `27.0607` edge `0.0549` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4184` n `116` status `ready` deltaP `12.0277` edge `0.0018` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1362` n `116` status `ready` deltaP `8.074` edge `-0.0003` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.6171` n `116` status `ready` deltaP `-2.2455` edge `-0.008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6236` n `116` status `ready` deltaP `-3.7425` edge `-0.0038` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.8869` n `92` status `ready` deltaP `9.1939` edge `0.0047` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.8918` n `92` status `ready` deltaP `0.6718` edge `-0.0261` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-0.9` n `116` status `ready` deltaP `-6.0706` edge `-0.0122` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.0753` n `116` status `ready` deltaP `8.6785` edge `0.2814` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1835` n `116` status `ready` deltaP `-2.7256` edge `-0.0405` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.455` n `116` status `ready` deltaP `-11.1544` edge `0.0224` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6761` n `116` status `ready` deltaP `-5.5441` edge `0.0209` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8498` n `116` status `ready` deltaP `-9.2935` edge `-0.0004` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0057` n `116` status `ready` deltaP `-2.3496` edge `-0.0378` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.5062` n `116` status `ready` deltaP `-11.2122` edge `-0.0409` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8245` n `116` status `ready` deltaP `-8.884` edge `-0.0474` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.0811` n `92` status `ready` deltaP `-10.7941` edge `-0.2698` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-6.4911` n `92` status `ready` deltaP `3.2759` edge `-0.5431` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8985` n `116` status `ready` deltaP `-4.3103` edge `-0.0591` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
