# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T15:37:30.408893+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10042`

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

- `market_context_high->commodity_1h` score `-0.2085` n `100` status `ready` deltaP `1.8024` edge `0.0072` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.2475` n `100` status `ready` deltaP `8.1037` edge `0.0152` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6537` n `100` status `ready` deltaP `-1.1976` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8459` n `100` status `ready` deltaP `3.2744` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9325` n `100` status `ready` deltaP `0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3227` n `100` status `ready` deltaP `-1.7006` edge `-0.0559` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3983` n `100` status `ready` deltaP `-10.5915` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5933` n `100` status `ready` deltaP `-11.3473` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0009` n `100` status `ready` deltaP `-5.2195` edge `-0.0062` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.4409` n `100` status `ready` deltaP `-2.2994` edge `-0.0575` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.1998` n `100` status `ready` deltaP `-13.994` edge `-0.0648` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3999` n `100` status `ready` deltaP `-16.811` edge `-0.1191` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2645` n `100` status `ready` deltaP `-6.1341` edge `-0.2031` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9833` n `100` status `ready` deltaP `0.9512` edge `-0.1631` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.4114` n `100` status `ready` deltaP `4.5569` edge `-4.6351` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-155.9205` n `100` status `ready` deltaP `-11.8598` edge `-12.8401` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `155.7658` n `14` status `thin_sample` deltaP `10.9973` edge `27.749` maxDD `-0.2256`
- `market_context_high->commodity_24h` score `3.1864` n `27` status `thin_sample` deltaP `30.7292` edge `0.1333` maxDD `-1.45`
- `news_risk_high->fx_4h` score `1.7608` n `14` status `thin_sample` deltaP `45.2744` edge `0.0126` maxDD `0.0`
- `news_risk_high->commodity_4h` score `1.4689` n `14` status `thin_sample` deltaP `39.9608` edge `0.0007` maxDD `-0.0513`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
