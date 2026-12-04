# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T05:37:34.591064+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7338`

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

- `market_context_high->unknown_4h` score `206.4653` n `116` status `ready` deltaP `0.2576` edge `17.2104` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1388` n `116` status `ready` deltaP `17.5108` edge `1.5594` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6223` n `116` status `ready` deltaP `37.7455` edge `0.2259` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.6169` n `116` status `ready` deltaP `10.4885` edge `0.1678` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.6757` n `116` status `ready` deltaP `16.148` edge `0.5843` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5632` n `116` status `ready` deltaP `14.5726` edge `0.0034` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.2312` n `116` status `ready` deltaP `6.6691` edge `0.0275` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1554` n `116` status `ready` deltaP `22.1744` edge `0.0518` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1215` n `116` status `ready` deltaP `12.1899` edge `0.0053` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2705` n `116` status `ready` deltaP `2.994` edge `0.0015` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5722` n `116` status `ready` deltaP `-3.1437` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7096` n `116` status `ready` deltaP `1.3421` edge `0.0989` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8151` n `116` status `ready` deltaP `-5.1724` edge `-0.0073` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8542` n `116` status `ready` deltaP `-2.4653` edge `0.0415` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9659` n `116` status `ready` deltaP `-2.39` edge `-0.0151` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.3224` n `116` status `ready` deltaP `-1.5875` edge `0.0442` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9031` n `116` status `ready` deltaP `-11.4277` edge `0.007` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1587` n `116` status `ready` deltaP `-5.1415` edge `0.013` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.3783` n `116` status `ready` deltaP `-13.4987` edge `-0.015` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.2781` n `116` status `ready` deltaP `0.6166` edge `-0.1774` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
