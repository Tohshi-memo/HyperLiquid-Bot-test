# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T00:22:25.415122+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6078`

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

- `market_context_high->unknown_4h` score `305.6342` n `113` status `ready` deltaP `1.8886` edge `25.4636` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `7.6181` n `113` status `ready` deltaP `17.1937` edge `1.8263` maxDD `-60.1393`
- `market_context_high->equity_24h` score `7.4339` n `113` status `ready` deltaP `16.341` edge `0.5302` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.5185` n `113` status `ready` deltaP `40.2486` edge `0.2839` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `3.0934` n `113` status `ready` deltaP `17.7018` edge `0.7557` maxDD `-24.836`
- `market_context_high->index_24h` score `1.8179` n `113` status `ready` deltaP `16.8618` edge `0.0786` maxDD `-0.1614`
- `market_context_high->fx_1h` score `0.5948` n `113` status `ready` deltaP `11.4011` edge `0.0019` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2146` n `113` status `ready` deltaP `6.3579` edge `0.0011` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2241` n `113` status `ready` deltaP `15.8216` edge `0.0455` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-0.2977` n `113` status `ready` deltaP `1.8692` edge `0.1482` maxDD `-13.2394`
- `market_context_high->commodity_1h` score `-0.316` n `113` status `ready` deltaP `4.022` edge `0.003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.575` n `113` status `ready` deltaP `-3.4365` edge `0.0004` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.7339` n `113` status `ready` deltaP `-0.3912` edge `0.0431` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-0.783` n `113` status `ready` deltaP `-0.4681` edge `0.1059` maxDD `-6.9193`
- `market_context_high->equity_1h` score `-0.8211` n `113` status `ready` deltaP `-1.4069` edge `-0.0031` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.9216` n `113` status `ready` deltaP `-6.3643` edge `-0.013` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.4791` n `113` status `ready` deltaP `-2.4058` edge `0.0819` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.7944` n `113` status `ready` deltaP `-10.5372` edge `0.015` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.8008` n `113` status `ready` deltaP `-15.3896` edge `-0.0376` maxDD `-2.1226`
- `market_context_high->crypto_alt_4h` score `-2.8287` n `113` status `ready` deltaP `6.3539` edge `0.3701` maxDD `-50.6758`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
