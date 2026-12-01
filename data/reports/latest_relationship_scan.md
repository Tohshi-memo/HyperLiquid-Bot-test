# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T17:52:33.285607+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7856`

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

- `market_context_high->unknown_4h` score `124.3016` n `116` status `ready` deltaP `0.41` edge `10.3624` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.8517` n `94` status `ready` deltaP `27.3382` edge `0.0644` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4355` n `116` status `ready` deltaP `12.3271` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0983` n `116` status `ready` deltaP `8.6838` edge `0.0005` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5875` n `116` status `ready` deltaP `-1.9461` edge `-0.0062` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6174` n `116` status `ready` deltaP `-3.5928` edge `-0.004` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8962` n `116` status `ready` deltaP `-5.9209` edge `-0.0127` maxDD `-1.0176`
- `market_context_high->fx_24h` score `-0.9093` n `94` status `ready` deltaP `8.6141` edge `0.0057` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.9404` n `116` status `ready` deltaP `9.5931` edge `0.2926` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.158` n `94` status `ready` deltaP `-0.9604` edge `-0.0374` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2552` n `116` status `ready` deltaP `-3.025` edge `-0.0477` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5378` n `116` status `ready` deltaP `-11.3068` edge `0.0128` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6247` n `116` status `ready` deltaP `-5.095` edge `0.0245` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8467` n `116` status `ready` deltaP `-9.2935` edge `0.0` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0738` n `116` status `ready` deltaP `-2.6545` edge `-0.0445` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4364` n `116` status `ready` deltaP `-11.0597` edge `-0.0361` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8167` n `116` status `ready` deltaP `-8.884` edge `-0.0464` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.2761` n `94` status `ready` deltaP `-11.824` edge `-0.2875` maxDD `-7.5515`
- `market_context_high->crypto_alt_4h` score `-6.9119` n `116` status `ready` deltaP `-4.4627` edge `-0.0598` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.8721` n `94` status `ready` deltaP `1.6437` edge `-0.6473` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
