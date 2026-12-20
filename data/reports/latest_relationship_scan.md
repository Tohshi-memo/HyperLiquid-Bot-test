# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T13:22:52.406977+00:00`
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
- `market_context_high->commodity_4h` score `-0.2343` n `98` status `ready` deltaP `8.2224` edge `0.0161` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6177` n `100` status `ready` deltaP `-0.7485` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8509` n `98` status `ready` deltaP `3.1795` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9325` n `100` status `ready` deltaP `0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.322` n `100` status `ready` deltaP `-1.5509` edge `-0.0568` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.4432` n `98` status `ready` deltaP `-11.4703` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5693` n `100` status `ready` deltaP `-11.0479` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0999` n `98` status `ready` deltaP `-6.3215` edge `-0.0071` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5572` n `100` status `ready` deltaP `-2.7485` edge `-0.0642` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.231` n `100` status `ready` deltaP `-14.2934` edge `-0.0654` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4444` n `98` status `ready` deltaP `-17.4869` edge `-0.1203` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.4001` n `98` status `ready` deltaP `-6.6264` edge `-0.2172` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.4586` n `98` status `ready` deltaP `-0.4449` edge `-0.1934` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1786` n `100` status `ready` deltaP `4.8563` edge `-4.6177` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-163.5955` n `98` status `ready` deltaP `-12.472` edge `-13.4756` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `282.5482` n `23` status `thin_sample` deltaP `13.7924` edge `30.6268` maxDD `-0.2256`
- `market_context_high->equity_24h` score `5.3812` n `18` status `thin_sample` deltaP `6.5972` edge `0.7556` maxDD `-2.5084`
- `news_risk_high->crypto_major_4h` score `1.7569` n `23` status `thin_sample` deltaP `24.7548` edge `0.0373` maxDD `-0.2427`
- `market_context_high->crypto_alt_24h` score `1.592` n `18` status `thin_sample` deltaP `9.2014` edge `0.373` maxDD `-5.8665`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
