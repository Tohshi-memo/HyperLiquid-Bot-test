# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T20:52:29.742208+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8080`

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

- `market_context_high->unknown_4h` score `313.1438` n `116` status `ready` deltaP `0.8674` edge `26.0962` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6513` n `116` status `ready` deltaP `30.4538` edge `0.1936` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3826` n `116` status `ready` deltaP `11.2792` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0192` n `116` status `ready` deltaP `10.0557` edge `0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2252` n `116` status `ready` deltaP `17.6605` edge `0.0331` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.4077` n `116` status `ready` deltaP `10.5078` edge `0.3548` maxDD `-24.836`
- `market_context_high->equity_24h` score `-0.4411` n `116` status `ready` deltaP `6.4955` edge `-0.0604` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.5083` n `116` status `ready` deltaP `1.4608` edge `0.0006` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6233` n `116` status `ready` deltaP `-2.8443` edge `-0.0048` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7085` n `116` status `ready` deltaP `-5.2395` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0223` n `116` status `ready` deltaP `-7.7173` edge `-0.0169` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3783` n `116` status `ready` deltaP `-4.6717` edge `-0.0525` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4683` n `116` status `ready` deltaP `-11.1544` edge `0.0207` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.4836` n `116` status `ready` deltaP `-4.0471` edge `0.0356` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1381` n `116` status `ready` deltaP `-14.4764` edge `-0.0028` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3293` n `116` status `ready` deltaP `-5.0935` edge `-0.061` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7121` n `116` status `ready` deltaP `-9.0337` edge `-0.032` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8902` n `116` status `ready` deltaP `-15.0231` edge `-0.0475` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5256` n `116` status `ready` deltaP `-0.0778` edge `-0.1934` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.7431` n `116` status `ready` deltaP `-0.3711` edge `0.2835` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
