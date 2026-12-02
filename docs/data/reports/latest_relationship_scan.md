# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T08:52:37.022904+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8746`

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

- `market_context_high->unknown_4h` score `201.5988` n `116` status `ready` deltaP `0.7149` edge `16.8018` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8646` n `116` status `ready` deltaP `29.7594` edge `0.216` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2892` n `116` status `ready` deltaP `9.6325` edge `0.0012` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1622` n `116` status `ready` deltaP `7.7691` edge `-0.0016` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3007` n `116` status `ready` deltaP `16.7924` edge `0.0292` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6493` n `116` status `ready` deltaP `-4.0419` edge `-0.0051` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7292` n `116` status `ready` deltaP `-4.1916` edge `-0.0094` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9281` n `116` status `ready` deltaP `-6.0706` edge `-0.0158` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1908` n `116` status `ready` deltaP `-2.7059` edge `-0.0285` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.2587` n `116` status `ready` deltaP `7.6114` edge `0.265` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.3254` n `116` status `ready` deltaP `-3.3244` edge `-0.0547` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.7027` n `116` status `ready` deltaP `-5.095` edge `0.0145` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7343` n `116` status `ready` deltaP `-14.0507` edge `0.0059` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1003` n `116` status `ready` deltaP `-13.1045` edge `-0.0071` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.5311` n `116` status `ready` deltaP `-3.874` edge `-0.095` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.6917` n `116` status `ready` deltaP `-12.7366` edge `-0.0462` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.791` n `116` status `ready` deltaP `-8.5846` edge `-0.0451` maxDD `-16.7721`
- `market_context_high->equity_24h` score `-5.1709` n `116` status `ready` deltaP `0.5927` edge `-0.4152` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-5.1805` n `116` status `ready` deltaP `-3.0292` edge `-0.2283` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-6.876` n `116` status `ready` deltaP `-5.3774` edge `-0.0491` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
