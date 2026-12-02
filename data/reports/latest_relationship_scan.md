# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T13:52:42.752959+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8220`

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

- `market_context_high->unknown_4h` score `261.9768` n `116` status `ready` deltaP `0.7149` edge `21.8333` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.573` n `116` status `ready` deltaP `29.7594` edge `0.1917` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2814` n `116` status `ready` deltaP `9.4828` edge `0.0012` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1708` n `116` status `ready` deltaP `7.7691` edge `-0.0027` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2761` n `116` status `ready` deltaP `16.966` edge `0.0312` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6809` n `116` status `ready` deltaP `-3.5928` edge `-0.0072` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7257` n `116` status `ready` deltaP `-5.2395` edge `-0.0069` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8591` n `116` status `ready` deltaP `-0.449` edge `-0.0159` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.059` n `116` status `ready` deltaP `-7.867` edge `-0.0206` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.2685` n `116` status `ready` deltaP `8.0687` edge `0.2607` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.4728` n `116` status `ready` deltaP `-4.0729` edge `-0.0686` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.6669` n `116` status `ready` deltaP `-13.5934` edge `0.0115` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.751` n `116` status `ready` deltaP `-5.2447` edge `0.0093` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.2011` n `116` status `ready` deltaP `-14.324` edge `-0.0119` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.9338` n `116` status `ready` deltaP `-5.0935` edge `-0.1385` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9702` n `116` status `ready` deltaP `-10.0816` edge `-0.0581` maxDD `-16.7721`
- `market_context_high->equity_24h` score `-3.0803` n `116` status `ready` deltaP `3.3705` edge `-0.2595` maxDD `-0.2397`
- `market_context_high->metal_4h` score `-3.1394` n `116` status `ready` deltaP `-15.6329` edge `-0.0642` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6096` n `116` status `ready` deltaP `-0.0778` edge `-0.2004` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.1943` n `116` status `ready` deltaP `-7.3591` edge `-0.0767` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
