# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T02:37:37.711621+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8078`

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

- `market_context_high->equity_24h` score `2.0238` n `92` status `ready` deltaP `11.9565` edge `0.1086` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.7847` n `92` status `ready` deltaP `20.8107` edge `0.019` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.513` n `92` status `ready` deltaP `9.3523` edge `0.0331` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3335` n `116` status `ready` deltaP `10.5307` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3265` n `113` status `ready` deltaP `4.9859` edge `-0.0041` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5348` n `116` status `ready` deltaP `-2.3952` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5493` n `116` status `ready` deltaP `-1.6467` edge `-0.0033` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.5594` n `113` status `ready` deltaP `10.9945` edge `0.3321` maxDD `-24.836`
- `market_context_high->metal_1h` score `-0.7591` n `116` status `ready` deltaP `-4.2742` edge `-0.0061` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8912` n `116` status `ready` deltaP `-1.0789` edge `-0.014` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-0.8932` n `113` status `ready` deltaP `1.2088` edge `0.0811` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-1.1086` n `92` status `ready` deltaP `6.4161` edge `-0.0052` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.5576` n `116` status `ready` deltaP `-5.095` edge `0.0331` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6213` n `113` status `ready` deltaP `-14.0217` edge `0.0202` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6431` n `113` status `ready` deltaP `-6.8786` edge `0.01` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9526` n `113` status `ready` deltaP `-8.0429` edge `-0.0159` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.6474` n `116` status `ready` deltaP `-7.5367` edge `-0.0328` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2585` n `92` status `ready` deltaP `-6.9746` edge `-0.1898` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.3912` n `113` status `ready` deltaP `-2.0937` edge `-0.0061` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.4029` n `92` status `ready` deltaP `-14.7721` edge `-0.2179` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
