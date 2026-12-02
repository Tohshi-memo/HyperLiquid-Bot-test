# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T15:07:36.662183+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8220`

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

- `market_context_high->unknown_4h` score `270.4956` n `116` status `ready` deltaP `0.7149` edge `22.5432` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5742` n `116` status `ready` deltaP `29.7594` edge `0.1918` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2985` n `116` status `ready` deltaP `9.7822` edge `0.0014` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1234` n `116` status `ready` deltaP `8.5313` edge `-0.0017` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.273` n `116` status `ready` deltaP `16.966` edge `0.0316` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6692` n `116` status `ready` deltaP `-3.4431` edge `-0.0067` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7366` n `116` status `ready` deltaP `-5.3892` edge `-0.0073` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8111` n `116` status `ready` deltaP `-0.449` edge `-0.0119` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.0528` n `116` status `ready` deltaP `8.5261` edge `0.2853` maxDD `-24.836`
- `market_context_high->metal_1h` score `-1.112` n `116` status `ready` deltaP `-8.4658` edge `-0.0234` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.5468` n `116` status `ready` deltaP `-4.3723` edge `-0.0761` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.611` n `116` status `ready` deltaP `-12.9836` edge `0.0146` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6988` n `116` status `ready` deltaP `-4.9453` edge `0.014` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1871` n `116` status `ready` deltaP `-14.324` edge `-0.0101` maxDD `-0.984`
- `market_context_high->equity_24h` score `-2.5487` n `116` status `ready` deltaP `3.3705` edge `-0.2152` maxDD `-0.2397`
- `market_context_high->equity_4h` score `-2.8394` n `116` status `ready` deltaP `-5.0935` edge `-0.1264` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9523` n `116` status `ready` deltaP `-9.9319` edge `-0.0568` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1394` n `116` status `ready` deltaP `-15.6329` edge `-0.0642` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5496` n `116` status `ready` deltaP `-0.0778` edge `-0.1954` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-7.0287` n `116` status `ready` deltaP `-4.3642` edge `0.1453` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
