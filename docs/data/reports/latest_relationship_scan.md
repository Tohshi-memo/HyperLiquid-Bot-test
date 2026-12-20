# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T16:07:33.118084+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10054`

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

- `market_context_high->commodity_1h` score `-0.2163` n `100` status `ready` deltaP `1.6527` edge `0.0072` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.257` n `100` status `ready` deltaP `7.9512` edge `0.015` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6788` n `100` status `ready` deltaP `-1.497` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8459` n `100` status `ready` deltaP `3.2744` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9445` n `100` status `ready` deltaP `0.0` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.336` n `100` status `ready` deltaP `-1.8503` edge `-0.0566` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3824` n `100` status `ready` deltaP `-10.2866` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6053` n `100` status `ready` deltaP `-11.497` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.4925` n `100` status `ready` deltaP `-2.5988` edge `-0.0598` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.231` n `100` status `ready` deltaP `-14.2934` edge `-0.0654` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3817` n `100` status `ready` deltaP `-16.5061` edge `-0.1188` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.248` n `100` status `ready` deltaP `-5.9817` edge `-0.202` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9325` n `100` status `ready` deltaP `1.2561` edge `-0.1609` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.391` n `100` status `ready` deltaP `4.4072` edge `-4.6324` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-155.9253` n `100` status `ready` deltaP `-11.8598` edge `-12.8405` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `170.8348` n `12` status `thin_sample` deltaP `9.8069` edge `35.5322` maxDD `-0.2256`
- `market_context_high->commodity_24h` score `3.411` n `29` status `thin_sample` deltaP `32.2617` edge `0.1221` maxDD `-1.45`
- `news_risk_high->commodity_4h` score `1.5341` n `12` status `thin_sample` deltaP `46.9512` edge `0.0066` maxDD `0.0`
- `news_risk_high->fx_4h` score `1.515` n `12` status `thin_sample` deltaP `45.2744` edge `0.0138` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
