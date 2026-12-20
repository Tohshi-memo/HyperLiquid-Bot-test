# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T20:52:28.669246+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10006`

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

- `market_context_high->commodity_24h` score `2.873` n `48` status `ready` deltaP `34.3714` edge `0.0534` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.6695` n `48` status `ready` deltaP `21.3452` edge `-0.0142` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.187` n `100` status `ready` deltaP `9.1763` edge `0.0158` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1984` n `100` status `ready` deltaP `1.9521` edge `0.0075` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6549` n `100` status `ready` deltaP `-1.1976` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8508` n `100` status `ready` deltaP `3.1368` edge `-0.0027` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9816` n `100` status `ready` deltaP `-0.4491` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.1847` n `48` status `ready` deltaP `-13.8913` edge `0.0304` maxDD `-2.1738`
- `market_context_high->crypto_alt_1h` score `-1.35` n `100` status `ready` deltaP `-2.0` edge `-0.0574` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3987` n `100` status `ready` deltaP `-10.5836` edge `-0.0057` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6065` n `100` status `ready` deltaP `-11.497` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0529` n `100` status `ready` deltaP `-5.8237` edge `-0.0065` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5632` n `100` status `ready` deltaP `-3.0479` edge `-0.0627` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.7196` n `48` status `ready` deltaP `-26.8887` edge `-0.0252` maxDD `-0.87`
- `market_context_high->equity_1h` score `-3.2813` n `100` status `ready` deltaP `-14.7425` edge `-0.0666` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4346` n `100` status `ready` deltaP `-17.1033` edge `-0.1216` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2549` n `100` status `ready` deltaP `-6.2796` edge `-0.2009` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.1434` n `48` status `ready` deltaP `2.0761` edge `-0.3819` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-6.0042` n `100` status `ready` deltaP `0.9605` edge `-0.1649` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-10.2448` n `48` status `ready` deltaP `-37.1036` edge `-0.7325` maxDD `-15.0192`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
