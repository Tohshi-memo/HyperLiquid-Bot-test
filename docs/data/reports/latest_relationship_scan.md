# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T04:07:28.329339+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7828`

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

- `market_context_high->unknown_4h` score `170.0772` n `116` status `ready` deltaP `0.7149` edge `14.175` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.005` n `116` status `ready` deltaP `29.7594` edge `0.2277` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3304` n `116` status `ready` deltaP `10.381` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1686` n `116` status `ready` deltaP `7.6167` edge `-0.0014` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3438` n `116` status `ready` deltaP `16.098` edge `0.0283` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6377` n `116` status `ready` deltaP `-3.8922` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6661` n `116` status `ready` deltaP `-3.1437` edge `-0.0083` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8565` n `116` status `ready` deltaP `-5.1724` edge `-0.0126` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.8891` n `116` status `ready` deltaP `10.3553` edge `0.2941` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2342` n `116` status `ready` deltaP `-2.7256` edge `-0.047` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.246` n `116` status `ready` deltaP `-2.7059` edge `-0.0331` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.62` n `116` status `ready` deltaP `-4.7956` edge `0.0231` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6978` n `116` status `ready` deltaP `-13.2885` edge `0.0055` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0917` n `116` status `ready` deltaP `-13.1045` edge `-0.006` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3912` n `116` status `ready` deltaP `-10.45` edge `-0.0364` maxDD `-2.1226`
- `market_context_high->equity_4h` score `-2.432` n `116` status `ready` deltaP `-3.874` edge `-0.0823` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7567` n `116` status `ready` deltaP `-8.4349` edge `-0.0417` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.6944` n `116` status `ready` deltaP `-5.807` edge `-0.2526` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.0013` n `116` status `ready` deltaP `0.5927` edge `-0.4844` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.5809` n `116` status `ready` deltaP `-3.2432` edge `-0.0255` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
