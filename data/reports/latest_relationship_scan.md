# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T09:22:25.330843+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8788`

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

- `market_context_high->unknown_4h` score `297.7877` n `116` status `ready` deltaP `1.1722` edge `24.8145` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.3589` n `116` status `ready` deltaP `35.4885` edge `0.219` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.7374` n `116` status `ready` deltaP `13.4041` edge `0.4823` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4597` n `116` status `ready` deltaP `12.6265` edge `0.0031` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.3734` n `116` status `ready` deltaP `8.2316` edge `-0.0041` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.1071` n `116` status `ready` deltaP `22.1744` edge `0.0456` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0946` n `116` status `ready` deltaP `11.7325` edge `0.0049` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.2251` n `116` status `ready` deltaP `3.8913` edge `0.008` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5516` n `116` status `ready` deltaP `-1.497` edge `-0.0046` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6836` n `116` status `ready` deltaP `-4.7904` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.967` n `116` status `ready` deltaP `-6.8191` edge `-0.0158` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0969` n `116` status `ready` deltaP `-2.2507` edge `0.0732` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3051` n `116` status `ready` deltaP `-3.9232` edge `-0.0481` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.3053` n `116` status `ready` deltaP `-8.4105` edge `0.0233` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1126` n `116` status `ready` deltaP `-13.8667` edge `-0.0036` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2993` n `116` status `ready` deltaP `-4.6362` edge `-0.0602` maxDD `-6.9605`
- `market_context_high->crypto_major_24h` score `-2.4265` n `116` status `ready` deltaP `8.1358` edge `0.652` maxDD `-63.3858`
- `market_context_high->crypto_alt_1h` score `-2.4431` n `116` status `ready` deltaP `-8.1355` edge `-0.0035` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9554` n `116` status `ready` deltaP `-15.328` edge `-0.0509` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-5.0207` n `116` status `ready` deltaP `-1.4667` edge `-0.2254` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
