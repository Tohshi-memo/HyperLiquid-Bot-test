# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T14:37:28.768508+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8060`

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

- `market_context_high->unknown_4h` score `62.9614` n `116` status `ready` deltaP `0.5625` edge `5.2497` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.7419` n `92` status `ready` deltaP `27.0607` edge `0.0571` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4176` n `116` status `ready` deltaP `12.0277` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1552` n `116` status `ready` deltaP `7.7691` edge `-0.0007` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5875` n `116` status `ready` deltaP `-1.9461` edge `-0.0062` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6049` n `116` status `ready` deltaP `-3.4431` edge `-0.0034` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8293` n `92` status `ready` deltaP `1.019` edge `-0.0232` maxDD `-0.2158`
- `market_context_high->fx_24h` score `-0.8665` n `92` status `ready` deltaP `9.5411` edge `0.005` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.8899` n `116` status `ready` deltaP `-6.0706` edge `-0.0109` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.0722` n `116` status `ready` deltaP `8.6785` edge `0.2818` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1196` n `116` status `ready` deltaP `-2.4262` edge `-0.0343` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4363` n `116` status `ready` deltaP `-11.1544` edge `0.0248` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6442` n `116` status `ready` deltaP `-5.3944` edge `0.024` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.849` n `116` status `ready` deltaP `-9.2935` edge `-0.0003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.965` n `116` status `ready` deltaP `-2.1972` edge `-0.0336` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4894` n `116` status `ready` deltaP `-11.2122` edge `-0.0395` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7754` n `116` status `ready` deltaP `-8.5846` edge `-0.0431` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.0155` n `92` status `ready` deltaP `-10.4469` edge `-0.2637` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-6.0817` n `92` status `ready` deltaP `3.6232` edge `-0.5113` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8781` n `116` status `ready` deltaP `-4.1579` edge `-0.0575` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
