# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T21:37:40.969580+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7716`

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

- `market_context_high->unknown_4h` score `161.4752` n `116` status `ready` deltaP `0.41` edge `13.4602` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6014` n `109` status `ready` deltaP `29.095` edge `0.1985` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3382` n `116` status `ready` deltaP `10.5307` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1782` n `116` status `ready` deltaP `7.3118` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.4055` n `109` status `ready` deltaP `15.5867` edge `0.0238` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5968` n `116` status `ready` deltaP `-2.0958` edge `-0.0064` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6594` n `116` status `ready` deltaP `-4.3413` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9055` n `116` status `ready` deltaP `-6.0706` edge `-0.0129` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9427` n `116` status `ready` deltaP `9.5931` edge `0.2923` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1814` n `109` status `ready` deltaP `-1.8078` edge `-0.0337` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2498` n `116` status `ready` deltaP `-2.8753` edge `-0.048` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4929` n `116` status `ready` deltaP `-10.697` edge `0.0145` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6294` n `116` status `ready` deltaP `-4.9453` edge `0.0229` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9764` n `116` status `ready` deltaP `-11.4277` edge `-0.0024` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3002` n `116` status `ready` deltaP `-3.874` edge `-0.0654` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4486` n `116` status `ready` deltaP `-11.2122` edge `-0.0361` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8681` n `116` status `ready` deltaP `-9.3331` edge `-0.05` maxDD `-16.7721`
- `market_context_high->equity_24h` score `-6.207` n `109` status `ready` deltaP `0.7964` edge `-0.5029` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-6.2628` n `109` status `ready` deltaP `-9.762` edge `-0.2736` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.0217` n `116` status `ready` deltaP `-5.2249` edge `-0.0688` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
