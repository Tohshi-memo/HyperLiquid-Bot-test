# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T04:07:29.739451+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7363`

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

- `market_context_high->unknown_4h` score `214.5149` n `116` status `ready` deltaP `0.2576` edge `17.8812` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.8876` n `116` status `ready` deltaP `17.5108` edge `1.5272` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6643` n `116` status `ready` deltaP `37.7455` edge `0.2294` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.2691` n `116` status `ready` deltaP `9.6205` edge `0.1446` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.4434` n `116` status `ready` deltaP `15.3858` edge `0.5596` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5391` n `116` status `ready` deltaP `14.1235` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1745` n `116` status `ready` deltaP `13.1045` edge `0.006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1624` n `116` status `ready` deltaP `22.1744` edge `0.0527` maxDD `-5.0429`
- `market_context_high->index_24h` score `0.1046` n `116` status `ready` deltaP `5.6274` edge `0.0239` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3165` n `116` status `ready` deltaP `2.2455` edge `0.0006` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.608` n `116` status `ready` deltaP `-3.7425` edge `-0.0018` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8203` n `116` status `ready` deltaP `0.5936` edge `0.0897` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8597` n `116` status `ready` deltaP `-2.4653` edge `0.0408` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.8821` n `116` status `ready` deltaP `-6.0706` edge `-0.0099` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0906` n `116` status `ready` deltaP `-3.2882` edge `-0.0251` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.6789` n `116` status `ready` deltaP `-2.5021` edge `0.0046` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.966` n `116` status `ready` deltaP `-12.0374` edge `0.003` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2296` n `116` status `ready` deltaP `-5.89` edge `0.0089` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.5679` n `116` status `ready` deltaP `-14.4134` edge `-0.0247` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4123` n `116` status `ready` deltaP `-0.2514` edge `-0.1828` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
