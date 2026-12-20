# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T13:07:34.497662+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10024`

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

- `market_context_high->commodity_1h` score `-0.2327` n `100` status `ready` deltaP `1.3533` edge `0.0071` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.2564` n `97` status `ready` deltaP `7.8121` edge `0.016` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6177` n `100` status `ready` deltaP `-0.7485` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8202` n `97` status `ready` deltaP `3.7686` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9193` n `100` status `ready` deltaP `0.2994` edge `-0.0033` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3126` n `100` status `ready` deltaP `-1.5509` edge `-0.0556` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.4203` n `97` status `ready` deltaP `-11.0495` edge `-0.0054` maxDD `-0.5753`
- `market_context_high->index_1h` score `-1.5693` n `100` status `ready` deltaP `-11.0479` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.138` n `97` status `ready` deltaP `-6.7372` edge `-0.0075` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.538` n `100` status `ready` deltaP `-2.7485` edge `-0.0626` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2286` n `100` status `ready` deltaP `-14.2934` edge `-0.0652` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4702` n `97` status `ready` deltaP `-17.9973` edge `-0.1202` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.4537` n `97` status `ready` deltaP `-7.0421` edge `-0.2213` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.6423` n `97` status `ready` deltaP `-0.7764` edge `-0.2065` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1582` n `100` status `ready` deltaP `4.8563` edge `-4.616` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-162.8575` n `97` status `ready` deltaP `-12.7876` edge `-13.412` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `274.4436` n `24` status `thin_sample` deltaP `13.9735` edge `28.5017` maxDD `-0.2256`
- `market_context_high->equity_24h` score `6.2731` n `17` status `thin_sample` deltaP `10.8456` edge `0.8935` maxDD `-2.1293`
- `market_context_high->crypto_alt_24h` score `2.0115` n `17` status `thin_sample` deltaP `13.1229` edge `0.4529` maxDD `-5.4904`
- `market_context_high->index_24h` score `1.6088` n `17` status `thin_sample` deltaP `19.0053` edge `0.1283` maxDD `-0.1395`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
