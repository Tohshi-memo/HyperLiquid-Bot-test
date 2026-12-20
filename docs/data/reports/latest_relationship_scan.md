# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T12:52:31.031124+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8472`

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
- `market_context_high->commodity_4h` score `-0.2766` n `96` status `ready` deltaP `7.3933` edge `0.0162` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6058` n `100` status `ready` deltaP `-0.5988` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8352` n `96` status `ready` deltaP `3.4807` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9193` n `100` status `ready` deltaP `0.2994` edge `-0.0033` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3243` n `100` status `ready` deltaP `-1.7006` edge `-0.0561` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3941` n `96` status `ready` deltaP `-10.6199` edge `-0.0051` maxDD `-0.5596`
- `market_context_high->index_1h` score `-1.5813` n `100` status `ready` deltaP `-11.1976` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.1745` n `96` status `ready` deltaP `-7.1646` edge `-0.0077` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5416` n `100` status `ready` deltaP `-2.7485` edge `-0.0629` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2298` n `100` status `ready` deltaP `-14.2934` edge `-0.0653` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.419` n `96` status `ready` deltaP `-17.6321` edge `-0.1181` maxDD `-8.2147`
- `market_context_high->crypto_alt_4h` score `-4.3344` n `96` status `ready` deltaP `-6.5803` edge `-0.2168` maxDD `-17.6015`
- `market_context_high->crypto_major_4h` score `-6.7056` n `96` status `ready` deltaP `-1.1179` edge `-0.2095` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1546` n `100` status `ready` deltaP `4.8563` edge `-4.6157` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-162.0131` n `96` status `ready` deltaP `-12.9573` edge `-13.3405` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `265.921` n `25` status `thin_sample` deltaP `10.2927` edge `26.5307` maxDD `-0.2439`
- `market_context_high->equity_24h` score `7.2286` n `16` status `thin_sample` deltaP `15.625` edge `1.0577` maxDD `-1.5924`
- `market_context_high->unknown_24h` score `4.7661` n `16` status `thin_sample` deltaP `-12.8472` edge `0.8512` maxDD `-0.6675`
- `market_context_high->crypto_alt_24h` score `2.759` n `16` status `thin_sample` deltaP `17.5347` edge `0.6091` maxDD `-4.0217`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
