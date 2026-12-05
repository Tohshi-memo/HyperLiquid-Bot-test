# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T01:22:26.471990+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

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

- `market_context_high->unknown_4h` score `333.877` n `109` status `ready` deltaP `1.8236` edge `27.8176` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `9.7471` n `109` status `ready` deltaP `19.2071` edge `1.9917` maxDD `-53.9425`
- `market_context_high->equity_24h` score `8.7239` n `109` status `ready` deltaP `18.2308` edge `0.6251` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.6689` n `109` status `ready` deltaP `40.5533` edge `0.2944` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `4.0217` n `109` status `ready` deltaP `19.6828` edge `0.8276` maxDD `-23.4573`
- `market_context_high->index_24h` score `2.4357` n `109` status `ready` deltaP `20.2392` edge `0.09` maxDD `-0.0894`
- `market_context_high->fx_1h` score `0.3956` n `109` status `ready` deltaP `11.5599` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.2018` n `109` status `ready` deltaP `16.4293` edge `0.0443` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.2399` n `109` status `ready` deltaP `5.9465` edge `0.0006` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2773` n `109` status `ready` deltaP `2.8347` edge `0.0017` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.3539` n `109` status `ready` deltaP `1.2223` edge `0.1447` maxDD `-13.1906`
- `market_context_high->index_1h` score `-0.6409` n `109` status `ready` deltaP `-4.6888` edge `0.0003` maxDD `-0.4295`
- `market_context_high->equity_4h` score `-0.6853` n `109` status `ready` deltaP `-0.7496` edge `0.119` maxDD `-6.8153`
- `market_context_high->commodity_4h` score `-0.8203` n `109` status `ready` deltaP `-2.0223` edge `0.0429` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.902` n `109` status `ready` deltaP `-2.6465` edge `-0.0052` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.9918` n `109` status `ready` deltaP `-7.61` edge `-0.0137` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.5057` n `109` status `ready` deltaP `-3.3649` edge `0.0816` maxDD `-16.51`
- `market_context_high->crypto_alt_4h` score `-1.5654` n `109` status `ready` deltaP `8.0751` edge `0.4622` maxDD `-46.0051`
- `market_context_high->index_4h` score `-1.7758` n `109` status `ready` deltaP `-11.1435` edge `0.017` maxDD `-0.9632`
- `market_context_high->metal_4h` score `-2.8684` n `109` status `ready` deltaP `-16.1907` edge `-0.0379` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
