# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T22:22:39.576473+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6114`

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

- `market_context_high->unknown_4h` score `293.8695` n `116` status `ready` deltaP `1.9344` edge `24.4829` maxDD `-0.2004`
- `market_context_high->equity_24h` score `5.8181` n `116` status `ready` deltaP `13.0927` edge `0.4172` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `5.4884` n `116` status `ready` deltaP `15.7747` edge `1.6158` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `5.217` n `116` status `ready` deltaP `39.1344` edge `0.2662` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.3283` n `116` status `ready` deltaP `17.6724` edge `0.6578` maxDD `-24.836`
- `market_context_high->index_24h` score `1.2439` n `116` status `ready` deltaP `13.6135` edge `0.0656` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4285` n `116` status `ready` deltaP `12.1774` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1721` n `116` status `ready` deltaP `7.1594` edge `0.0012` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1779` n `116` status `ready` deltaP `16.6188` edge `0.0461` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.2768` n `116` status `ready` deltaP `2.994` edge `0.0007` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5179` n `116` status `ready` deltaP `2.5397` edge `0.1155` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.608` n `116` status `ready` deltaP `-3.8922` edge `-0.0008` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8136` n `116` status `ready` deltaP `-1.3983` edge `0.0396` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9538` n `116` status `ready` deltaP `-6.8191` edge `-0.0141` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.965` n `116` status `ready` deltaP `-2.6894` edge `-0.013` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-0.9971` n `116` status `ready` deltaP `-0.5204` edge `0.0788` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8055` n `116` status `ready` deltaP `-10.3606` edge `0.0124` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-1.8914` n `116` status `ready` deltaP `-3.0457` edge `0.0333` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8358` n `116` status `ready` deltaP `-15.6329` edge `-0.0389` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.624` n `116` status `ready` deltaP `3.0472` edge `-0.1391` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
