# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T15:22:54.557673+00:00`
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
- `market_context_high->commodity_4h` score `-0.2388` n `100` status `ready` deltaP `8.2561` edge `0.0153` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6417` n `100` status `ready` deltaP `-1.0479` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.838` n `100` status `ready` deltaP `3.4268` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9325` n `100` status `ready` deltaP `0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3266` n `100` status `ready` deltaP `-1.7006` edge `-0.0564` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3991` n `100` status `ready` deltaP `-10.5915` edge `-0.0057` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5933` n `100` status `ready` deltaP `-11.3473` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0131` n `100` status `ready` deltaP `-5.372` edge `-0.0062` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.4409` n `100` status `ready` deltaP `-2.2994` edge `-0.0575` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.1974` n `100` status `ready` deltaP `-13.994` edge `-0.0646` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4015` n `100` status `ready` deltaP `-16.811` edge `-0.1193` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2668` n `100` status `ready` deltaP `-6.1341` edge `-0.2034` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9929` n `100` status `ready` deltaP `0.9512` edge `-0.1639` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.415` n `100` status `ready` deltaP `4.5569` edge `-4.6354` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-155.9205` n `100` status `ready` deltaP `-11.8598` edge `-12.8401` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `148.1664` n `15` status `thin_sample` deltaP `11.4735` edge `24.6249` maxDD `-0.2256`
- `market_context_high->commodity_24h` score `3.0757` n `26` status `thin_sample` deltaP `29.8745` edge `0.1397` maxDD `-1.45`
- `news_risk_high->fx_4h` score `1.5955` n `15` status `thin_sample` deltaP `38.7601` edge `0.0117` maxDD `-0.002`
- `news_risk_high->commodity_4h` score `0.8309` n `15` status `thin_sample` deltaP `33.9228` edge `-0.0035` maxDD `-0.1008`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
