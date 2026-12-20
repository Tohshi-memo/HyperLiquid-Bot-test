# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T22:52:32.497197+00:00`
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

- `market_context_high->commodity_24h` score `1.9027` n `56` status `ready` deltaP `25.692` edge `0.0304` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.1023` n `56` status `ready` deltaP `11.5238` edge `-0.0177` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1161` n `100` status `ready` deltaP `10.3151` edge `0.0173` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2483` n `101` status `ready` deltaP `1.1279` edge `0.0066` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.597` n `101` status `ready` deltaP `-0.495` edge `-0.0036` maxDD `-0.428`
- `market_context_high->fx_4h` score `-0.8598` n `100` status `ready` deltaP `3.0533` edge `-0.0033` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.0092` n `101` status `ready` deltaP `-0.7944` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.3775` n `100` status `ready` deltaP `-10.207` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->crypto_alt_1h` score `-1.4932` n `101` status `ready` deltaP `-2.4752` edge `-0.0619` maxDD `-5.7099`
- `market_context_high->index_1h` score `-1.5933` n `101` status `ready` deltaP `-11.2942` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_24h` score `-1.6261` n `56` status `ready` deltaP `-18.9509` edge `0.009` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-2.0189` n `100` status `ready` deltaP `-5.2938` edge `-0.0072` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.6145` n `101` status `ready` deltaP `-3.2237` edge `-0.0658` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.0764` n `56` status `ready` deltaP `-31.0554` edge `-0.0401` maxDD `-1.1157`
- `market_context_high->equity_1h` score `-3.3209` n `101` status `ready` deltaP `-14.6795` edge `-0.0671` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.4576` n `100` status `ready` deltaP `-17.1857` edge `-0.124` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1972` n `100` status `ready` deltaP `-6.0548` edge `-0.195` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0326` n `100` status `ready` deltaP `0.5753` edge `-0.1647` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-7.6851` n `56` status `ready` deltaP `-5.0668` edge `-0.5902` maxDD `-24.2365`
- `market_context_high->equity_24h` score `-12.3345` n `56` status `ready` deltaP `-40.9726` edge `-0.8908` maxDD `-19.0586`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
