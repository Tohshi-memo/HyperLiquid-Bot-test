# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T22:37:46.171726+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9636`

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

- `market_context_high->commodity_24h` score `2.0501` n `55` status `ready` deltaP `27.0556` edge `0.0336` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.244` n `55` status `ready` deltaP `12.5952` edge `-0.0172` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1208` n `100` status `ready` deltaP `10.2401` edge `0.0172` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2171` n `100` status `ready` deltaP `1.6527` edge `0.0071` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.5662` n `100` status `ready` deltaP `-0.1497` edge `-0.0035` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8539` n `100` status `ready` deltaP `3.1368` edge `-0.0031` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9696` n `100` status `ready` deltaP `-0.2994` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3219` n `100` status `ready` deltaP `-2.0` edge `-0.0538` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3726` n `100` status `ready` deltaP `-10.1277` edge `-0.0054` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5574` n `100` status `ready` deltaP `-10.8982` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_24h` score `-1.5752` n `55` status `ready` deltaP `-18.3989` edge `0.0116` maxDD `-2.2711`
- `market_context_high->metal_4h` score `-2.0066` n `100` status `ready` deltaP `-5.2158` edge `-0.0067` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5032` n `100` status `ready` deltaP `-2.8982` edge `-0.0587` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.0331` n `55` status `ready` deltaP `-30.6009` edge `-0.0382` maxDD `-1.0656`
- `market_context_high->equity_1h` score `-3.2274` n `100` status `ready` deltaP `-14.2934` edge `-0.0651` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4416` n `100` status `ready` deltaP `-17.1033` edge `-0.1225` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.19` n `100` status `ready` deltaP `-5.9757` edge `-0.1946` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0105` n `100` status `ready` deltaP `0.6565` edge `-0.1634` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-7.1452` n `55` status `ready` deltaP `-4.2875` edge `-0.5528` maxDD `-22.1066`
- `market_context_high->equity_24h` score `-12.0515` n `55` status `ready` deltaP `-40.5505` edge `-0.8701` maxDD `-18.3704`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
