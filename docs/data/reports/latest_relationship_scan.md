# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T01:52:35.187711+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7320`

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

- `market_context_high->unknown_4h` score `217.4741` n `116` status `ready` deltaP `0.2576` edge `18.1278` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7207` n `116` status `ready` deltaP `37.7455` edge `0.2341` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.4051` n `116` status `ready` deltaP `17.3372` edge `1.4665` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9332` n `116` status `ready` deltaP `8.7524` edge `0.1224` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.1194` n `116` status `ready` deltaP `14.0139` edge `0.5272` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5399` n `116` status `ready` deltaP `14.1235` edge `0.0034` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1741` n `116` status `ready` deltaP `22.1744` edge `0.0542` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1586` n `116` status `ready` deltaP `12.7996` edge `0.006` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0394` n `116` status `ready` deltaP `4.4121` edge `0.02` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3834` n `116` status `ready` deltaP `1.1976` edge `-0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7023` n `116` status `ready` deltaP `-5.0898` edge `-0.0049` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.9442` n `116` status `ready` deltaP `-3.6849` edge `0.0381` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-0.956` n `116` status `ready` deltaP `-0.0052` edge `0.0763` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.9733` n `116` status `ready` deltaP `-7.1185` edge `-0.0146` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3728` n `116` status `ready` deltaP `-4.6355` edge `-0.0523` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0558` n `116` status `ready` deltaP `-13.1045` edge `-0.0014` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0995` n `116` status `ready` deltaP `-3.7216` edge `-0.0412` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.317` n `116` status `ready` deltaP `-6.3391` edge `0.0007` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7988` n `116` status `ready` deltaP `-15.7853` edge `-0.0348` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5947` n `116` status `ready` deltaP `-1.4667` edge `-0.1899` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
