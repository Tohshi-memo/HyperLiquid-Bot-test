# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T13:52:50.527492+00:00`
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

- `market_context_high->commodity_4h` score `-0.1937` n `100` status `ready` deltaP `9.0183` edge `0.016` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2327` n `100` status `ready` deltaP `1.3533` edge `0.0071` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6297` n `100` status `ready` deltaP `-0.8982` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8206` n `100` status `ready` deltaP `3.7317` edge `-0.0028` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9576` n `100` status `ready` deltaP `-0.1497` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3617` n `100` status `ready` deltaP `-1.7006` edge `-0.0609` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3991` n `100` status `ready` deltaP `-10.5915` edge `-0.0057` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5945` n `100` status `ready` deltaP `-11.3473` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0253` n `100` status `ready` deltaP `-5.5244` edge `-0.0062` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.6004` n `100` status `ready` deltaP `-2.7485` edge `-0.0678` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2406` n `100` status `ready` deltaP `-14.2934` edge `-0.0662` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3872` n `100` status `ready` deltaP `-16.5061` edge `-0.1195` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2447` n `100` status `ready` deltaP `-5.8293` edge `-0.2026` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0799` n `100` status `ready` deltaP `0.4939` edge `-0.1681` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1774` n `100` status `ready` deltaP `4.8563` edge `-4.6176` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-164.2893` n `100` status `ready` deltaP `-11.8598` edge `-13.5375` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `280.7809` n `21` status `thin_sample` deltaP `13.3783` edge `33.3441` maxDD `-0.2256`
- `market_context_high->equity_24h` score `2.3761` n `20` status `thin_sample` deltaP `-0.625` edge `0.529` maxDD `-3.0984`
- `news_risk_high->fx_4h` score `1.7633` n `21` status `thin_sample` deltaP `31.446` edge `0.0088` maxDD `-0.0148`
- `market_context_high->commodity_24h` score `1.5824` n `20` status `thin_sample` deltaP `23.2986` edge `0.1921` maxDD `-1.45`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
