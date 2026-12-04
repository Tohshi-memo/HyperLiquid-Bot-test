# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T20:07:28.931199+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6771`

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

- `market_context_high->unknown_4h` score `302.0471` n `116` status `ready` deltaP `1.6296` edge `25.1664` maxDD `-0.2004`
- `market_context_high->equity_24h` score `5.0487` n `116` status `ready` deltaP `12.7455` edge `0.3554` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `4.9819` n `116` status `ready` deltaP `38.2663` edge `0.2524` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.8246` n `116` status `ready` deltaP `15.7747` edge `1.5307` maxDD `-63.3858`
- `market_context_high->crypto_major_4h` score `2.0024` n `116` status `ready` deltaP `16.9102` edge `0.6211` maxDD `-24.836`
- `market_context_high->index_24h` score `1.1448` n `116` status `ready` deltaP `13.4399` edge `0.0585` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4285` n `116` status `ready` deltaP `12.1774` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0936` n `116` status `ready` deltaP `18.1813` edge `0.0465` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1729` n `116` status `ready` deltaP `7.1594` edge `0.0011` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3289` n `116` status `ready` deltaP `2.0958` edge `0.0` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5935` n `116` status `ready` deltaP `2.2403` edge `0.1078` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.6018` n `116` status `ready` deltaP `-3.7425` edge `-0.001` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8104` n `116` status `ready` deltaP `-1.3983` edge `0.04` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9701` n `116` status `ready` deltaP `-7.1185` edge `-0.0142` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.9994` n `116` status `ready` deltaP `-2.6894` edge `-0.0174` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1398` n `116` status `ready` deltaP `-1.435` edge `0.0666` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.868` n `116` status `ready` deltaP `-11.4277` edge `0.0115` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-1.9795` n `116` status `ready` deltaP `-3.4948` edge `0.025` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.825` n `116` status `ready` deltaP `-15.6329` edge `-0.038` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.5892` n `116` status `ready` deltaP `3.0472` edge `-0.1362` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
