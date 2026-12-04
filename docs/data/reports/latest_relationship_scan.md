# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T03:52:27.176066+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7334`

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

- `market_context_high->unknown_4h` score `214.6877` n `116` status `ready` deltaP `0.2576` edge `17.8956` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.8322` n `116` status `ready` deltaP `17.5108` edge `1.5201` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6691` n `116` status `ready` deltaP `37.7455` edge `0.2298` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.2048` n `116` status `ready` deltaP `9.4469` edge `0.1404` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.4144` n `116` status `ready` deltaP `15.2334` edge `0.5569` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5391` n `116` status `ready` deltaP `14.1235` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1753` n `116` status `ready` deltaP `13.1045` edge `0.0061` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.164` n `116` status `ready` deltaP `22.1744` edge `0.0529` maxDD `-5.0429`
- `market_context_high->index_24h` score `0.0823` n `116` status `ready` deltaP `5.4538` edge `0.0232` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.325` n `116` status `ready` deltaP `2.0958` edge `0.0005` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6182` n `116` status `ready` deltaP `-3.8922` edge `-0.0021` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8398` n `116` status `ready` deltaP `0.4439` edge `0.0882` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8699` n `116` status `ready` deltaP `-2.6178` edge `0.0405` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.8915` n `116` status `ready` deltaP `-6.2203` edge `-0.0101` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1124` n `116` status `ready` deltaP `-3.4379` edge `-0.0269` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.7258` n `116` status `ready` deltaP `-2.6545` edge `-0.0004` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9691` n `116` status `ready` deltaP `-12.0374` edge `0.0026` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2421` n `116` status `ready` deltaP `-6.0397` edge `0.0083` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.5957` n `116` status `ready` deltaP `-14.5658` edge `-0.026` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.437` n `116` status `ready` deltaP `-0.425` edge `-0.1837` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
