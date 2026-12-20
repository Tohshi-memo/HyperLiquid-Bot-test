# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T14:23:44.518126+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10040`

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

- `market_context_high->commodity_4h` score `-0.2024` n `100` status `ready` deltaP `8.8659` edge `0.0159` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2249` n `100` status `ready` deltaP `1.503` edge `0.0071` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6177` n `100` status `ready` deltaP `-0.7485` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8372` n `100` status `ready` deltaP `3.4268` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9696` n `100` status `ready` deltaP `-0.2994` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3672` n `100` status `ready` deltaP `-1.7006` edge `-0.0616` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.407` n `100` status `ready` deltaP `-10.7439` edge `-0.0057` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5933` n `100` status `ready` deltaP `-11.3473` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0375` n `100` status `ready` deltaP `-5.6768` edge `-0.0062` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5609` n `100` status `ready` deltaP `-2.5988` edge `-0.0655` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.225` n `100` status `ready` deltaP `-14.1437` edge `-0.0659` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4061` n `100` status `ready` deltaP `-16.811` edge `-0.1199` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2754` n `100` status `ready` deltaP `-6.1341` edge `-0.2045` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0811` n `100` status `ready` deltaP `0.4939` edge `-0.1682` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.2182` n `100` status `ready` deltaP `4.7066` edge `-4.62` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-164.2989` n `100` status `ready` deltaP `-11.8598` edge `-13.5383` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `296.3845` n `19` status `thin_sample` deltaP `12.877` edge `38.9191` maxDD `-0.2256`
- `market_context_high->commodity_24h` score `2.6472` n `22` status `thin_sample` deltaP `25.8523` edge `0.1716` maxDD `-1.45`
- `news_risk_high->fx_4h` score `2.0814` n `19` status `thin_sample` deltaP `40.1636` edge `0.0103` maxDD `-0.002`
- `news_risk_high->crypto_major_4h` score `1.2324` n `19` status `thin_sample` deltaP `20.1781` edge `0.039` maxDD `-0.2427`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
