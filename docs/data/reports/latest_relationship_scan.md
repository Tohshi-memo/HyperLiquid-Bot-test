# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T12:37:28.281385+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7376`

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

- `market_context_high->unknown_4h` score `265.7512` n `116` status `ready` deltaP `1.0198` edge `22.1458` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.7567` n `116` status `ready` deltaP `37.7455` edge `0.2371` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.3123` n `116` status `ready` deltaP `14.3187` edge `0.5499` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.9962` n `116` status `ready` deltaP `8.2316` edge `0.0478` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4745` n `116` status `ready` deltaP `12.9259` edge `0.003` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1777` n `116` status `ready` deltaP `13.2569` edge `0.0054` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1406` n `116` status `ready` deltaP `22.1744` edge `0.0499` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.1397` n `116` status `ready` deltaP `4.2385` edge `0.0128` maxDD `-0.2158`
- `market_context_high->crypto_major_24h` score `-0.3708` n `116` status `ready` deltaP `10.3927` edge `0.9005` maxDD `-63.3858`
- `market_context_high->commodity_1h` score `-0.4629` n `116` status `ready` deltaP `-0.1497` edge `-0.0022` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6384` n `116` status `ready` deltaP `-4.0419` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8732` n `116` status `ready` deltaP `-1.3525` edge `0.0959` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0029` n `116` status `ready` deltaP `-7.1185` edge `-0.0184` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1508` n `116` status `ready` deltaP `-6.4288` edge `0.0299` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.1656` n `116` status `ready` deltaP `-2.7256` edge `-0.0382` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0273` n `116` status `ready` deltaP `-12.6472` edge `-0.0008` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0456` n `116` status `ready` deltaP `-3.4167` edge `-0.0358` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3075` n `116` status `ready` deltaP `-7.6864` edge `0.0109` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0828` n `116` status `ready` deltaP `-16.3951` edge `-0.0544` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9511` n `116` status `ready` deltaP `-1.4667` edge `-0.2196` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
