# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T15:52:30.141388+00:00`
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

- `market_context_high->unknown_4h` score `276.7679` n `116` status `ready` deltaP `1.6296` edge `23.0598` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6499` n `116` status `ready` deltaP `37.7455` edge `0.2282` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.1866` n `116` status `ready` deltaP `15.7747` edge `1.4489` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.7031` n `116` status `ready` deltaP `10.8358` edge `0.256` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.5652` n `116` status `ready` deltaP `16.4529` edge `0.5681` maxDD `-24.836`
- `market_context_high->index_24h` score `0.8734` n `116` status `ready` deltaP `11.8774` edge `0.0463` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4534` n `116` status `ready` deltaP `12.6265` edge `0.0023` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0391` n `116` status `ready` deltaP `20.6119` edge `0.0473` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.047` n `116` status `ready` deltaP `9.446` edge `0.002` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3087` n `116` status `ready` deltaP `2.3952` edge `0.0006` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6197` n `116` status `ready` deltaP `-4.0419` edge `-0.0013` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7135` n `116` status `ready` deltaP `1.4918` edge `0.0974` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8753` n `116` status `ready` deltaP `-2.4653` edge `0.0388` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9834` n `116` status `ready` deltaP `-7.4179` edge `-0.0139` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0134` n `116` status `ready` deltaP `-3.1385` edge `-0.0162` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.2946` n `116` status `ready` deltaP `-2.807` edge `0.0559` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.97` n `116` status `ready` deltaP `-13.1045` edge `0.0096` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1385` n `116` status `ready` deltaP `-4.8421` edge `0.0136` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7266` n `116` status `ready` deltaP `-15.6329` edge `-0.0298` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.7` n `116` status `ready` deltaP `2.3527` edge `-0.1408` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
