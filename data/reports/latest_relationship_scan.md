# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T16:37:31.116798+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7411`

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

- `market_context_high->unknown_4h` score `251.3081` n `116` status `ready` deltaP `0.2576` edge `20.9473` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.8455` n `116` status `ready` deltaP `37.7455` edge `0.2445` maxDD `-3.3879`
- `market_context_high->equity_24h` score `1.6368` n `116` status `ready` deltaP `8.7524` edge `0.0977` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `1.5469` n `116` status `ready` deltaP `12.9969` edge `1.129` maxDD `-63.3858`
- `market_context_high->crypto_major_4h` score `1.0996` n `116` status `ready` deltaP `13.709` edge `0.5267` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4823` n `116` status `ready` deltaP `13.0756` edge `0.003` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1663` n `116` status `ready` deltaP `22.1744` edge `0.0532` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1452` n `116` status `ready` deltaP `12.6472` edge `0.0053` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0862` n `116` status `ready` deltaP `4.4121` edge `0.0161` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4644` n `116` status `ready` deltaP `-0.1497` edge `-0.0024` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7459` n `116` status `ready` deltaP `-5.8383` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0224` n `116` status `ready` deltaP `-7.4179` edge `-0.0189` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.0759` n `116` status `ready` deltaP `-5.5141` edge `0.0334` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.1555` n `116` status `ready` deltaP `-1.8016` edge `0.0627` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.4546` n `116` status `ready` deltaP `-5.384` edge `-0.0578` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0683` n `116` status `ready` deltaP `-13.1045` edge `-0.003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1916` n `116` status `ready` deltaP `-3.7216` edge `-0.053` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.5437` n `116` status `ready` deltaP `-8.2852` edge `-0.0154` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.3037` n `116` status `ready` deltaP `-18.3768` edge `-0.0596` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9103` n `116` status `ready` deltaP `-1.4667` edge `-0.2162` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
