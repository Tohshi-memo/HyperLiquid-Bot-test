# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T09:52:29.401033+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8764`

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

- `market_context_high->unknown_4h` score `297.8357` n `116` status `ready` deltaP `1.1722` edge `24.8185` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.4239` n `116` status `ready` deltaP `35.8358` edge `0.2221` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.8312` n `116` status `ready` deltaP `13.5565` edge `0.4933` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.476` n `116` status `ready` deltaP `12.9259` edge `0.0032` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.473` n `116` status `ready` deltaP `8.2316` edge `0.0042` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.1117` n `116` status `ready` deltaP `22.1744` edge `0.0462` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1104` n `116` status `ready` deltaP `12.0374` edge `0.0049` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.2167` n `116` status `ready` deltaP `3.8913` edge `0.0087` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5337` n `116` status `ready` deltaP `-1.1976` edge `-0.0043` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.675` n `116` status `ready` deltaP `-4.6407` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9873` n `116` status `ready` deltaP `-7.1185` edge `-0.0164` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0377` n `116` status `ready` deltaP `-2.101` edge `0.0798` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.2817` n `116` status `ready` deltaP `-8.1056` edge `0.0243` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.291` n `116` status `ready` deltaP `-3.9232` edge `-0.0463` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0928` n `116` status `ready` deltaP `-13.5618` edge `-0.0031` maxDD `-0.984`
- `market_context_high->crypto_major_24h` score `-2.137` n `116` status `ready` deltaP `8.483` edge `0.6868` maxDD `-63.3858`
- `market_context_high->equity_4h` score `-2.2585` n `116` status `ready` deltaP `-4.3314` edge `-0.057` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3987` n `116` status `ready` deltaP `-8.1355` edge `0.0022` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9846` n `116` status `ready` deltaP `-15.6329` edge `-0.0513` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-5.0027` n `116` status `ready` deltaP `-1.4667` edge `-0.2239` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
