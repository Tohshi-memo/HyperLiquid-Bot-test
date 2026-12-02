# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T17:07:38.164345+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8124`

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

- `market_context_high->unknown_4h` score `285.7358` n `116` status `ready` deltaP `0.8674` edge `23.8122` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6681` n `116` status `ready` deltaP `30.4538` edge `0.195` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3663` n `116` status `ready` deltaP `10.9798` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.042` n `116` status `ready` deltaP `9.7508` edge `0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2322` n `116` status `ready` deltaP `17.6605` edge `0.0322` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.6056` n `116` status `ready` deltaP `9.7456` edge `0.3345` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.6124` n `116` status `ready` deltaP `-2.6946` edge `-0.0044` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.6306` n `116` status `ready` deltaP `0.5927` edge `-0.0038` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.7108` n `116` status `ready` deltaP `-5.0898` edge `-0.006` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0457` n `116` status `ready` deltaP `-7.7173` edge `-0.0199` maxDD `-1.0176`
- `market_context_high->equity_24h` score `-1.3439` n `116` status `ready` deltaP `4.5858` edge `-0.1229` maxDD `-0.2397`
- `market_context_high->equity_1h` score `-1.4595` n `116` status `ready` deltaP `-4.3723` edge `-0.0649` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5353` n `116` status `ready` deltaP `-12.069` edge `0.0182` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6044` n `116` status `ready` deltaP `-4.7956` edge `0.0251` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1268` n `116` status `ready` deltaP `-14.0191` edge `-0.0044` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4455` n `116` status `ready` deltaP `-5.0935` edge `-0.0759` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8267` n `116` status `ready` deltaP `-9.6325` edge `-0.0427` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0278` n `116` status `ready` deltaP `-15.6329` edge `-0.0549` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4296` n `116` status `ready` deltaP `-0.0778` edge `-0.1854` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.4269` n `116` status `ready` deltaP `-2.9753` edge `0.2132` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
