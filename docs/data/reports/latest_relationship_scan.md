# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T14:37:50.140832+00:00`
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

- `market_context_high->unknown_4h` score `268.9104` n `116` status `ready` deltaP `0.7149` edge `22.4111` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5742` n `116` status `ready` deltaP `29.7594` edge `0.1918` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2814` n `116` status `ready` deltaP `9.4828` edge `0.0012` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1424` n `116` status `ready` deltaP `8.2264` edge `-0.0021` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2745` n `116` status `ready` deltaP `16.966` edge `0.0314` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6684` n `116` status `ready` deltaP `-3.4431` edge `-0.0066` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7358` n `116` status `ready` deltaP `-5.3892` edge `-0.0072` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8327` n `116` status `ready` deltaP `-0.449` edge `-0.0137` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.0917` n `116` status `ready` deltaP `-8.1664` edge `-0.0228` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.1458` n `116` status `ready` deltaP `8.3736` edge `0.2744` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.5273` n `116` status `ready` deltaP `-4.3723` edge `-0.0736` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.6339` n `116` status `ready` deltaP `-13.2885` edge `0.0137` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7386` n `116` status `ready` deltaP `-5.095` edge `0.0099` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1949` n `116` status `ready` deltaP `-14.324` edge `-0.0111` maxDD `-0.984`
- `market_context_high->equity_24h` score `-2.7827` n `116` status `ready` deltaP `3.3705` edge `-0.2347` maxDD `-0.2397`
- `market_context_high->equity_4h` score `-2.8948` n `116` status `ready` deltaP `-5.0935` edge `-0.1335` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9788` n `116` status `ready` deltaP `-10.0816` edge `-0.0592` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1454` n `116` status `ready` deltaP `-15.6329` edge `-0.0647` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.576` n `116` status `ready` deltaP `-0.0778` edge `-0.1976` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.1171` n `116` status `ready` deltaP `-7.3591` edge `-0.0668` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
