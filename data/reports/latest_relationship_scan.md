# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T19:52:38.520291+00:00`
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

- `market_context_high->unknown_4h` score `153.056` n `116` status `ready` deltaP `0.41` edge `12.7586` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `2.8366` n `102` status `ready` deltaP `28.3395` edge `0.1398` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3701` n `116` status `ready` deltaP `11.1295` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1695` n `116` status `ready` deltaP `7.4642` edge `-0.0005` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5976` n `116` status `ready` deltaP `-2.0958` edge `-0.0065` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.6332` n `102` status `ready` deltaP `12.4387` edge `0.0156` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6602` n `116` status `ready` deltaP `-4.3413` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9328` n `116` status `ready` deltaP `-6.5197` edge `-0.0134` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9341` n `116` status `ready` deltaP `9.5931` edge `0.2934` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1806` n `102` status `ready` deltaP `-1.348` edge `-0.0367` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.3199` n `116` status `ready` deltaP `-3.6238` edge `-0.052` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5371` n `116` status `ready` deltaP `-11.3068` edge `0.0129` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7026` n `116` status `ready` deltaP `-5.6938` edge `0.0185` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9123` n `116` status `ready` deltaP `-10.3606` edge `-0.0013` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.206` n `116` status `ready` deltaP `-3.1118` edge `-0.0584` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.3708` n `116` status `ready` deltaP `-10.45` edge `-0.0347` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.9102` n `116` status `ready` deltaP `-9.7822` edge `-0.0524` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-6.5783` n `102` status `ready` deltaP `-12.2958` edge `-0.283` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.9275` n `102` status `ready` deltaP `1.2561` edge `-0.566` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-7.043` n `116` status `ready` deltaP `-5.5298` edge `-0.0695` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
