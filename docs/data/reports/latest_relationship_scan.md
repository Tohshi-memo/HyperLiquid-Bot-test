# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T19:22:35.643895+00:00`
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

- `market_context_high->unknown_4h` score `153.5216` n `116` status `ready` deltaP `0.41` edge `12.7974` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `2.5874` n `100` status `ready` deltaP `28.1042` edge `0.1206` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3857` n `116` status `ready` deltaP `11.4289` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1513` n `116` status `ready` deltaP `7.7691` edge `-0.0002` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.596` n `116` status `ready` deltaP `-2.0958` edge `-0.0063` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6423` n `116` status `ready` deltaP `-4.0419` edge `-0.0042` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.7037` n `100` status `ready` deltaP `11.4583` edge `0.0131` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9149` n `116` status `ready` deltaP `-6.2203` edge `-0.0131` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9468` n `116` status `ready` deltaP `9.4407` edge `0.2928` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1801` n `100` status `ready` deltaP `-1.2361` edge `-0.0374` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2856` n `116` status `ready` deltaP `-3.3244` edge `-0.0496` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5402` n `116` status `ready` deltaP `-11.3068` edge `0.0125` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6863` n `116` status `ready` deltaP `-5.5441` edge `0.0196` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8941` n `116` status `ready` deltaP `-10.0557` edge `-0.001` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1699` n `116` status `ready` deltaP `-2.807` edge `-0.0558` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.3708` n `116` status `ready` deltaP `-10.45` edge `-0.0347` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.9016` n `116` status `ready` deltaP `-9.7822` edge `-0.0513` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.3204` n `100` status `ready` deltaP `-12.7917` edge `-0.2854` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.0289` n `116` status `ready` deltaP `-5.3774` edge `-0.0687` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.2149` n `100` status `ready` deltaP `1.3681` edge `-0.5907` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
