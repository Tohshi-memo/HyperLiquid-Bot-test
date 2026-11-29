# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T07:37:26.663706+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8578`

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

- `market_context_high->equity_24h` score `4.0596` n `39` status `ready` deltaP `12.4733` edge `0.2742` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.4429` n `39` status `ready` deltaP `29.2468` edge `0.0175` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.7763` n `72` status `ready` deltaP `12.7994` edge `0.0015` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1984` n `72` status `ready` deltaP `7.2493` edge `0.0078` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.16` n `72` status `ready` deltaP `6.3456` edge `0.0033` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0794` n `72` status `ready` deltaP `2.4784` edge `0.0079` maxDD `-0.4347`
- `market_context_high->commodity_24h` score `-0.1747` n `39` status `ready` deltaP `25.9749` edge `-0.0399` maxDD `-10.1198`
- `market_context_high->index_24h` score `-0.3964` n `39` status `ready` deltaP `0.6544` edge `0.0153` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-0.4082` n `72` status `ready` deltaP `3.3932` edge `-0.0147` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.5002` n `72` status `ready` deltaP `-1.6467` edge `-0.0038` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.5944` n `72` status `ready` deltaP `2.3374` edge `0.0071` maxDD `-0.4441`
- `market_context_high->fx_24h` score `-0.6091` n `39` status `ready` deltaP `0.3605` edge `-0.0128` maxDD `-0.8958`
- `market_context_high->crypto_major_1h` score `-1.3163` n `72` status `ready` deltaP `-5.0649` edge `-0.0075` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2059` n `72` status `ready` deltaP `-19.021` edge `0.0018` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7327` n `72` status `ready` deltaP `-17.5474` edge `-0.1579` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.183` n `72` status `ready` deltaP `-22.7981` edge `-0.0218` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.3826` n `72` status `ready` deltaP `-9.2066` edge `-0.1085` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.0369` n `72` status `ready` deltaP `-8.8754` edge `-0.2434` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.6876` n `39` status `ready` deltaP `-33.7874` edge `-0.6504` maxDD `-37.1984`
- `market_context_high->crypto_alt_4h` score `-18.8688` n `72` status `ready` deltaP `-29.5393` edge `-0.616` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
