# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T17:22:33.416798+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6807`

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

- `market_context_high->unknown_4h` score `294.7067` n `116` status `ready` deltaP `1.6296` edge `24.5547` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7543` n `116` status `ready` deltaP `37.7455` edge `0.2369` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.4611` n `116` status `ready` deltaP `15.7747` edge `1.4841` maxDD `-63.3858`
- `market_context_high->equity_24h` score `4.2592` n `116` status `ready` deltaP `11.8774` edge `0.2954` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.687` n `116` status `ready` deltaP `16.6053` edge `0.5827` maxDD `-24.836`
- `market_context_high->index_24h` score `0.9981` n `116` status `ready` deltaP `12.7455` edge `0.0509` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4122` n `116` status `ready` deltaP `11.878` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0006` n `116` status `ready` deltaP `19.9174` edge `0.047` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1` n `116` status `ready` deltaP `8.5313` edge `0.0013` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3398` n `116` status `ready` deltaP `1.9461` edge `-0.0004` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6368` n `116` status `ready` deltaP `-4.3413` edge `-0.0015` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6902` n `116` status `ready` deltaP `1.7912` edge `0.0984` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8547` n `116` status `ready` deltaP `-2.1605` edge `0.0394` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9982` n `116` status `ready` deltaP `-7.5676` edge `-0.0148` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0664` n `116` status `ready` deltaP `-3.4379` edge `-0.021` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1792` n `116` status `ready` deltaP `-1.8923` edge `0.0646` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9233` n `116` status `ready` deltaP `-12.3423` edge `0.0105` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0777` n `116` status `ready` deltaP `-4.2433` edge `0.0174` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7998` n `116` status `ready` deltaP `-15.6329` edge `-0.0359` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6295` n `116` status `ready` deltaP `2.8736` edge `-0.1384` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
