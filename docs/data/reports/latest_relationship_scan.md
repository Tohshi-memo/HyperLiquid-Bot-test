# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T03:07:35.405893+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7804`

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

- `market_context_high->unknown_4h` score `171.8784` n `116` status `ready` deltaP `0.7149` edge `14.3251` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0326` n `116` status `ready` deltaP `29.7594` edge `0.23` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3631` n `116` status `ready` deltaP `10.9798` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1655` n `116` status `ready` deltaP `7.6167` edge `-0.001` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3235` n `116` status `ready` deltaP `16.4452` edge `0.0286` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6641` n `116` status `ready` deltaP `-4.3413` edge `-0.005` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6747` n `116` status `ready` deltaP `-3.2934` edge `-0.0084` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8347` n `116` status `ready` deltaP `-4.873` edge `-0.0118` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.8775` n `116` status `ready` deltaP `10.2029` edge `0.2966` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2529` n `116` status `ready` deltaP `-2.8753` edge `-0.0484` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.258` n `116` status `ready` deltaP `-2.7059` edge `-0.0341` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.613` n `116` status `ready` deltaP `-4.7956` edge `0.024` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6505` n `116` status `ready` deltaP `-12.6788` edge `0.0075` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0893` n `116` status `ready` deltaP `-13.1045` edge `-0.0057` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.367` n `116` status `ready` deltaP `-10.2975` edge `-0.0354` maxDD `-2.1226`
- `market_context_high->equity_4h` score `-2.4157` n `116` status `ready` deltaP `-3.874` edge `-0.0802` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.794` n `116` status `ready` deltaP `-8.884` edge `-0.0435` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.8087` n `116` status `ready` deltaP `-6.5014` edge `-0.2575` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.2007` n `116` status `ready` deltaP `0.2455` edge `-0.4987` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.6311` n `116` status `ready` deltaP `-3.5481` edge `-0.0299` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
