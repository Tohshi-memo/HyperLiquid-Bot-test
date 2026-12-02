# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T08:22:27.052950+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8744`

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

- `market_context_high->unknown_4h` score `195.4068` n `116` status `ready` deltaP `0.7149` edge `16.2858` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8754` n `116` status `ready` deltaP `29.7594` edge `0.2169` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2977` n `116` status `ready` deltaP `9.7822` edge `0.0013` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1615` n `116` status `ready` deltaP `7.7691` edge `-0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3211` n `116` status `ready` deltaP `16.4452` edge `0.0289` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6392` n `116` status `ready` deltaP `-3.8922` edge `-0.0048` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7339` n `116` status `ready` deltaP `-4.1916` edge `-0.01` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9164` n `116` status `ready` deltaP `-5.9209` edge `-0.0153` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1968` n `116` status `ready` deltaP `-2.7059` edge `-0.029` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.2352` n `116` status `ready` deltaP `7.7639` edge `0.267` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2888` n `116` status `ready` deltaP `-3.025` edge `-0.052` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6793` n `116` status `ready` deltaP `-4.9453` edge `0.0165` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7421` n `116` status `ready` deltaP `-14.0507` edge `0.0049` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0964` n `116` status `ready` deltaP `-13.1045` edge `-0.0066` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.5061` n `116` status `ready` deltaP `-3.874` edge `-0.0918` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.6589` n `116` status `ready` deltaP `-12.4317` edge `-0.0455` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7691` n `116` status `ready` deltaP `-8.4349` edge `-0.0433` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.2347` n `116` status `ready` deltaP `-3.3764` edge `-0.2305` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.2561` n `116` status `ready` deltaP `0.5927` edge `-0.4223` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8305` n `116` status `ready` deltaP `-5.0725` edge `-0.0453` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
