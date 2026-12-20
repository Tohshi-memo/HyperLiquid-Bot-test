# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T13:37:49.623070+00:00`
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

- `market_context_high->commodity_4h` score `-0.2141` n `99` status `ready` deltaP `8.6244` edge `0.016` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2327` n `100` status `ready` deltaP `1.3533` edge `0.0071` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6177` n `100` status `ready` deltaP `-0.7485` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8363` n `99` status `ready` deltaP `3.4599` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9445` n `100` status `ready` deltaP `0.0` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.336` n `100` status `ready` deltaP `-1.5509` edge `-0.0586` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.4208` n `99` status `ready` deltaP `-11.0249` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5813` n `100` status `ready` deltaP `-11.1976` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0628` n `99` status `ready` deltaP `-5.9175` edge `-0.0067` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5788` n `100` status `ready` deltaP `-2.7485` edge `-0.066` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2358` n `100` status `ready` deltaP `-14.2934` edge `-0.0658` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4178` n `99` status `ready` deltaP `-16.9901` edge `-0.1202` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.3299` n `99` status `ready` deltaP `-6.2223` edge `-0.2109` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.2743` n `99` status `ready` deltaP `0.0293` edge `-0.1812` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1774` n `100` status `ready` deltaP `4.8563` edge `-4.6176` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-163.5504` n `99` status `ready` deltaP `-12.1628` edge `-13.4739` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `272.8294` n `22` status `thin_sample` deltaP `13.5947` edge `30.9197` maxDD `-0.2256`
- `market_context_high->equity_24h` score `4.5222` n `19` status `thin_sample` deltaP `2.7961` edge `0.6364` maxDD `-2.8012`
- `news_risk_high->crypto_major_4h` score `1.6331` n `22` status `thin_sample` deltaP `23.7666` edge `0.0385` maxDD `-0.2427`
- `news_risk_high->fx_4h` score `1.5829` n `22` status `thin_sample` deltaP `27.7023` edge `0.008` maxDD `-0.0244`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
