# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T23:07:26.826703+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8020`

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

- `market_context_high->unknown_4h` score `303.2136` n `116` status `ready` deltaP `0.7149` edge `25.2697` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6309` n `116` status `ready` deltaP `30.4538` edge `0.1919` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.374` n `116` status `ready` deltaP `11.1295` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0389` n `116` status `ready` deltaP `9.7508` edge `0.001` maxDD `-1.3462`
- `market_context_high->equity_24h` score `-0.1257` n `116` status `ready` deltaP `7.3635` edge `-0.0399` maxDD `-0.2397`
- `market_context_high->fx_24h` score `-0.2189` n `116` status `ready` deltaP `17.6605` edge `0.0339` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.2358` n `116` status `ready` deltaP `11.7273` edge `0.3687` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.3744` n `116` status `ready` deltaP `2.8496` edge `0.0025` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6334` n `116` status `ready` deltaP `-2.994` edge `-0.0051` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.682` n `116` status `ready` deltaP `-4.7904` edge `-0.0043` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.999` n `116` status `ready` deltaP `-7.4179` edge `-0.0159` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2832` n `116` status `ready` deltaP `-3.7735` edge `-0.0463` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.4438` n `116` status `ready` deltaP `-3.8974` edge `0.0397` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4904` n `116` status `ready` deltaP `-11.4592` edge `0.0199` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0488` n `116` status `ready` deltaP `-13.1045` edge `-0.0005` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0795` n `116` status `ready` deltaP `-3.874` edge `-0.0371` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.6911` n `116` status `ready` deltaP `-9.0337` edge `-0.0293` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8782` n `116` status `ready` deltaP `-15.0231` edge `-0.0465` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6866` n `116` status `ready` deltaP `-0.425` edge `-0.2045` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.3912` n `116` status `ready` deltaP `1.1914` edge `0.3182` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
