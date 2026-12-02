# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T11:22:30.456772+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8180`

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

- `market_context_high->unknown_4h` score `231.54` n `116` status `ready` deltaP `0.7149` edge `19.2969` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6834` n `116` status `ready` deltaP `29.7594` edge `0.2009` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2549` n `116` status `ready` deltaP `9.0337` edge `0.0008` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1954` n `116` status `ready` deltaP `7.3118` edge `-0.0028` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2823` n `116` status `ready` deltaP `16.966` edge `0.0304` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6704` n `116` status `ready` deltaP `-4.3413` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7292` n `116` status `ready` deltaP `-4.1916` edge `-0.0094` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9873` n `116` status `ready` deltaP `-6.9688` edge `-0.0174` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.0451` n `116` status `ready` deltaP `-1.6642` edge `-0.0233` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.3356` n `116` status `ready` deltaP `-3.1747` edge `-0.057` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-1.3406` n `116` status `ready` deltaP `7.6114` edge `0.2545` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-1.6653` n `116` status `ready` deltaP `-4.7956` edge `0.0173` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7242` n `116` status `ready` deltaP `-14.0507` edge `0.0072` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1261` n `116` status `ready` deltaP `-13.2569` edge `-0.0094` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.6614` n `116` status `ready` deltaP `-3.874` edge `-0.1117` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8369` n `116` status `ready` deltaP `-9.0337` edge `-0.048` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9037` n `116` status `ready` deltaP `-14.2609` edge `-0.0537` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-4.2234` n `116` status `ready` deltaP `1.9816` edge `-0.3455` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.8688` n `116` status `ready` deltaP `-1.2931` edge `-0.2139` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.1109` n `116` status `ready` deltaP `-6.4444` edge `-0.0721` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
