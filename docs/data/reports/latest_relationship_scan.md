# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T21:22:29.367307+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7764`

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

- `market_context_high->unknown_4h` score `311.1506` n `116` status `ready` deltaP `0.8674` edge `25.9301` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6465` n `116` status `ready` deltaP `30.4538` edge `0.1932` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3748` n `116` status `ready` deltaP `11.1295` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0199` n `116` status `ready` deltaP `10.0557` edge `0.0014` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2244` n `116` status `ready` deltaP `17.6605` edge `0.0332` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.3401` n `116` status `ready` deltaP `6.8427` edge `-0.0543` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `-0.3935` n `116` status `ready` deltaP `10.6602` edge `0.3556` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.4745` n `116` status `ready` deltaP `1.808` edge `0.0011` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6233` n `116` status `ready` deltaP `-2.8443` edge `-0.0048` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6991` n `116` status `ready` deltaP `-5.0898` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0036` n `116` status `ready` deltaP `-7.4179` edge `-0.0165` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3526` n `116` status `ready` deltaP `-4.522` edge `-0.0502` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.4649` n `116` status `ready` deltaP `-3.8974` edge `0.037` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4706` n `116` status `ready` deltaP `-11.1544` edge `0.0204` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1191` n `116` status `ready` deltaP `-14.1716` edge `-0.0024` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2855` n `116` status `ready` deltaP `-4.9411` edge `-0.0564` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.6973` n `116` status `ready` deltaP `-8.884` edge `-0.0311` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.906` n `116` status `ready` deltaP `-15.1756` edge `-0.0478` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5532` n `116` status `ready` deltaP `-0.0778` edge `-0.1957` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.6634` n `116` status `ready` deltaP `-0.0239` edge `0.2914` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
