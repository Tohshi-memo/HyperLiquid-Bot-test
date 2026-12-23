# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T07:07:37.908579+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10084`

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

- `market_context_high->metal_24h` score `-0.085` n `109` status `ready` deltaP `8.7427` edge `0.0341` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7273` n `123` status `ready` deltaP `-4.4715` edge `-0.0079` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8961` n `123` status `ready` deltaP `2.185` edge `-0.0177` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2329` n `123` status `ready` deltaP `-2.2674` edge `-0.006` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.2642` n `123` status `ready` deltaP `3.6077` edge `0.0009` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5622` n `123` status `ready` deltaP `-12.0427` edge `-0.0123` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9097` n `123` status `ready` deltaP `-11.5744` edge `-0.0114` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3057` n `123` status `ready` deltaP `-4.1666` edge `-0.0219` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.8509` n `109` status `ready` deltaP `-4.1571` edge `-0.11` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.4142` n `123` status `ready` deltaP `-9.3496` edge `-0.1278` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.5164` n `109` status `ready` deltaP `-14.0737` edge `-0.0471` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9051` n `123` status `ready` deltaP `-15.0915` edge `-0.1384` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0501` n `109` status `ready` deltaP `-2.9355` edge `-0.0154` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0625` n `123` status `ready` deltaP `-17.7559` edge `-0.1081` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.5738` n `123` status `ready` deltaP `-12.0235` edge `-0.1587` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.433` n `123` status `ready` deltaP `-4.37` edge `-0.2389` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.4454` n `123` status `ready` deltaP `-1.8293` edge `-0.2664` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.3541` n `109` status `ready` deltaP `-18.0906` edge `-0.5408` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.8365` n `109` status `ready` deltaP `-26.072` edge `-1.6019` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
