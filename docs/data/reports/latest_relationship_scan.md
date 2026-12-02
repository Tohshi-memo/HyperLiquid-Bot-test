# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T08:07:31.822726+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8726`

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

- `market_context_high->unknown_4h` score `193.2096` n `116` status `ready` deltaP `0.7149` edge `16.1027` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8814` n `116` status `ready` deltaP `29.7594` edge `0.2174` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2977` n `116` status `ready` deltaP `9.7822` edge `0.0013` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1615` n `116` status `ready` deltaP `7.7691` edge `-0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3317` n `116` status `ready` deltaP `16.2716` edge `0.0287` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6392` n `116` status `ready` deltaP `-3.8922` edge `-0.0048` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7354` n `116` status `ready` deltaP `-4.1916` edge `-0.0102` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9164` n `116` status `ready` deltaP `-5.9209` edge `-0.0153` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.2004` n `116` status `ready` deltaP `-2.7059` edge `-0.0293` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.2163` n `116` status `ready` deltaP `7.9163` edge `0.2684` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2763` n `116` status `ready` deltaP `-2.8753` edge `-0.0514` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6738` n `116` status `ready` deltaP `-4.9453` edge `0.0172` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7445` n `116` status `ready` deltaP `-14.0507` edge `0.0046` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.094` n `116` status `ready` deltaP `-13.1045` edge `-0.0063` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4944` n `116` status `ready` deltaP `-3.874` edge `-0.0903` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.6407` n `116` status `ready` deltaP `-12.2792` edge `-0.045` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7652` n `116` status `ready` deltaP `-8.4349` edge `-0.0428` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.2642` n `116` status `ready` deltaP `-3.55` edge `-0.2318` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.3089` n `116` status `ready` deltaP `0.5927` edge `-0.4267` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.807` n `116` status `ready` deltaP `-4.9201` edge `-0.0433` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
