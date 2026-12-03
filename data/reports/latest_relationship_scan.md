# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T05:52:38.461802+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8660`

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

- `market_context_high->unknown_4h` score `253.1326` n `116` status `ready` deltaP `0.5625` edge `21.0973` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9521` n `116` status `ready` deltaP `33.058` edge `0.2013` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4262` n `116` status `ready` deltaP `12.0277` edge `0.0028` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1153` n `116` status `ready` deltaP `12.7944` edge `0.4066` maxDD `-24.836`
- `market_context_high->fx_4h` score `0.0771` n `116` status `ready` deltaP `11.4277` edge `0.0047` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.0307` n `116` status `ready` deltaP `21.3063` edge `0.0416` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.0142` n `116` status `ready` deltaP `8.2316` edge `-0.0364` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.2611` n `116` status `ready` deltaP `3.8913` edge `0.005` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5617` n `116` status `ready` deltaP `-1.7964` edge `-0.0039` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.703` n `116` status `ready` deltaP `-5.0898` edge `-0.005` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9881` n `116` status `ready` deltaP `-7.1185` edge `-0.0165` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.2567` n `116` status `ready` deltaP `-3.1489` edge `0.0587` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3417` n `116` status `ready` deltaP `-4.3723` edge `-0.0498` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4206` n `116` status `ready` deltaP `-10.0873` edge `0.0197` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1529` n `116` status `ready` deltaP `-14.4764` edge `-0.0047` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.348` n `116` status `ready` deltaP `-5.0935` edge `-0.0634` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.5702` n `116` status `ready` deltaP `-8.884` edge `-0.0148` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9822` n `116` status `ready` deltaP `-15.6329` edge `-0.0511` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.0996` n `116` status `ready` deltaP `5.7052` edge `0.4537` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.1107` n `116` status `ready` deltaP `-1.4667` edge `-0.2329` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
