# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T15:37:52.612727+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `10046`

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

- `news_risk_high->unknown_1h` score `22.2418` n `39` status `ready` deltaP `-3.7655` edge `1.9047` maxDD `-1.0892`
- `news_risk_high->crypto_major_4h` score `4.7298` n `37` status `ready` deltaP `29.3219` edge `0.2376` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.3015` n `37` status `ready` deltaP `20.534` edge `0.1969` maxDD `-2.3598`
- `news_risk_high->metal_4h` score `1.4409` n `37` status `ready` deltaP `21.9883` edge `0.0027` maxDD `-0.0039`
- `news_risk_high->crypto_alt_1h` score `0.5017` n `39` status `ready` deltaP `10.6403` edge `0.0438` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.3606` n `39` status `ready` deltaP `10.3601` edge `0.04` maxDD `-2.3599`
- `news_risk_high->metal_1h` score `-0.0203` n `39` status `ready` deltaP `3.3779` edge `0.0009` maxDD `-0.0087`
- `market_context_high->metal_1h` score `-0.7323` n `140` status `ready` deltaP `-5.7613` edge `0.001` maxDD `-0.185`
- `market_context_high->metal_24h` score `-1.2341` n `140` status `ready` deltaP `3.3634` edge `0.0093` maxDD `-0.8617`
- `market_context_high->equity_1h` score `-1.3482` n `140` status `ready` deltaP `-3.9393` edge `0.0094` maxDD `-7.4783`
- `news_risk_high->equity_4h` score `-1.3818` n `37` status `ready` deltaP `-9.0022` edge `-0.0494` maxDD `-1.0853`
- `market_context_high->equity_4h` score `-1.5602` n `140` status `ready` deltaP `-8.8284` edge `0.083` maxDD `-10.2672`
- `market_context_high->metal_4h` score `-1.6283` n `140` status `ready` deltaP `-12.0079` edge `0.002` maxDD `-0.4559`
- `news_risk_high->commodity_4h` score `-1.85` n `37` status `ready` deltaP `0.0` edge `0.0` maxDD `0.0`
- `news_risk_high->index_4h` score `-1.85` n `37` status `ready` deltaP `0.0` edge `0.0` maxDD `0.0`
- `news_risk_high->fx_4h` score `-1.85` n `37` status `ready` deltaP `0.0` edge `0.0` maxDD `0.0`
- `news_risk_high->commodity_1h` score `-1.95` n `39` status `ready` deltaP `0.0` edge `0.0` maxDD `0.0`
- `news_risk_high->index_1h` score `-1.95` n `39` status `ready` deltaP `0.0` edge `0.0` maxDD `0.0`
- `news_risk_high->fx_1h` score `-1.95` n `39` status `ready` deltaP `0.0` edge `0.0` maxDD `0.0`
- `news_risk_high->equity_1h` score `-2.2989` n `39` status `ready` deltaP `-15.899` edge `-0.0295` maxDD `-0.8196`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
