# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T16:22:29.317787+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6783`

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

- `market_context_high->unknown_4h` score `282.5567` n `116` status `ready` deltaP `1.6296` edge `23.5422` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6799` n `116` status `ready` deltaP `37.7455` edge `0.2307` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.2849` n `116` status `ready` deltaP `15.7747` edge `1.4615` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.9073` n `116` status `ready` deltaP `11.183` edge `0.2707` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.5949` n `116` status `ready` deltaP `16.4529` edge `0.5719` maxDD `-24.836`
- `market_context_high->index_24h` score `0.9216` n `116` status `ready` deltaP `12.2246` edge `0.048` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4363` n `116` status `ready` deltaP `12.3271` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0285` n `116` status `ready` deltaP `20.4383` edge `0.0471` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.0652` n `116` status `ready` deltaP `9.1411` edge `0.0017` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3188` n `116` status `ready` deltaP `2.2455` edge `0.0003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6283` n `116` status `ready` deltaP `-4.1916` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6972` n `116` status `ready` deltaP `1.6415` edge `0.0985` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8737` n `116` status `ready` deltaP `-2.4653` edge `0.039` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9873` n `116` status `ready` deltaP `-7.4179` edge `-0.0144` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0235` n `116` status `ready` deltaP `-3.1385` edge `-0.0175` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.2467` n `116` status `ready` deltaP `-2.5021` edge `0.06` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.951` n `116` status `ready` deltaP `-12.7996` edge `0.01` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1034` n `116` status `ready` deltaP `-4.5427` edge `0.0161` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7494` n `116` status `ready` deltaP `-15.6329` edge `-0.0317` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6566` n `116` status `ready` deltaP `2.7` edge `-0.1395` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
