# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T18:52:31.668205+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7776`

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

- `market_context_high->unknown_4h` score `153.1676` n `116` status `ready` deltaP `0.41` edge `12.7679` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `2.335` n `98` status `ready` deltaP `27.8593` edge `0.1012` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4028` n `116` status `ready` deltaP `11.7283` edge `0.0018` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1331` n `116` status `ready` deltaP `8.074` edge `0.0001` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5773` n `116` status `ready` deltaP `-1.7964` edge `-0.0059` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.626` n `116` status `ready` deltaP `-3.7425` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.7755` n `98` status `ready` deltaP `10.4379` edge `0.0107` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9047` n `116` status `ready` deltaP `-6.0706` edge `-0.0128` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.946` n `116` status `ready` deltaP `9.4407` edge `0.2929` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1803` n `98` status `ready` deltaP `-1.1338` edge `-0.0381` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.256` n `116` status `ready` deltaP `-3.025` edge `-0.0478` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.541` n `116` status `ready` deltaP `-11.3068` edge `0.0124` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6473` n `116` status `ready` deltaP `-5.2447` edge `0.0226` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8839` n `116` status `ready` deltaP `-9.9033` edge `-0.0007` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1449` n `116` status `ready` deltaP `-2.807` edge `-0.0526` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.3842` n `116` status `ready` deltaP `-10.6024` edge `-0.0348` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8657` n `116` status `ready` deltaP `-9.4828` edge `-0.0487` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.3643` n `98` status `ready` deltaP `-13.322` edge `-0.2875` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-6.9951` n `116` status `ready` deltaP `-5.0725` edge `-0.0664` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.5223` n `98` status `ready` deltaP `1.4704` edge `-0.617` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
