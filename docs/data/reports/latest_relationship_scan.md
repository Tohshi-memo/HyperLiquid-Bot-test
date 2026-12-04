# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T05:07:28.942585+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7337`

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

- `market_context_high->unknown_4h` score `210.7505` n `116` status `ready` deltaP `0.2576` edge `17.5675` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.0943` n `116` status `ready` deltaP `17.5108` edge `1.5537` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6391` n `116` status `ready` deltaP `37.7455` edge `0.2273` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.5142` n `116` status `ready` deltaP `10.3149` edge `0.1604` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.6124` n `116` status `ready` deltaP `15.9956` edge `0.5772` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5547` n `116` status `ready` deltaP `14.4229` edge `0.0033` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.189` n `116` status `ready` deltaP `6.3219` edge `0.0263` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1578` n `116` status `ready` deltaP `22.1744` edge `0.0521` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1389` n `116` status `ready` deltaP `12.4947` edge `0.0055` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2799` n `116` status `ready` deltaP `2.8443` edge `0.0013` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5738` n `116` status `ready` deltaP `-3.1437` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7307` n `116` status `ready` deltaP `1.1924` edge `0.0972` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8393` n `116` status `ready` deltaP `-5.4718` edge `-0.0084` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8542` n `116` status `ready` deltaP `-2.4653` edge `0.0415` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0134` n `116` status `ready` deltaP `-2.6894` edge `-0.0192` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.4514` n `116` status `ready` deltaP `-1.8923` edge `0.0297` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9306` n `116` status `ready` deltaP `-11.7325` edge `0.0055` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1751` n `116` status `ready` deltaP `-5.2912` edge `0.0119` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.4459` n `116` status `ready` deltaP `-13.8036` edge `-0.0186` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.3124` n `116` status `ready` deltaP `0.443` edge `-0.1791` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
