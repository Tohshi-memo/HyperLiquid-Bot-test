# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T12:37:35.315153+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8200`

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

- `market_context_high->unknown_4h` score `250.422` n `116` status `ready` deltaP `0.7149` edge `20.8704` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.609` n `116` status `ready` deltaP `29.7594` edge `0.1947` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2557` n `116` status `ready` deltaP `9.0337` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2064` n `116` status `ready` deltaP `7.1594` edge `-0.0032` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2792` n `116` status `ready` deltaP `16.966` edge `0.0308` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6891` n `116` status `ready` deltaP `-4.6407` edge `-0.0062` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7152` n `116` status `ready` deltaP `-4.0419` edge `-0.0086` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.9301` n `116` status `ready` deltaP `-0.7962` edge `-0.0195` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.0013` n `116` status `ready` deltaP `-7.2682` edge `-0.0172` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.3154` n `116` status `ready` deltaP `7.9163` edge `0.2557` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.3847` n `116` status `ready` deltaP `-3.4741` edge `-0.0613` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.7097` n `116` status `ready` deltaP `-5.2447` edge `0.0146` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7109` n `116` status `ready` deltaP `-14.0507` edge `0.0089` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1695` n `116` status `ready` deltaP `-13.8667` edge `-0.0109` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8186` n `116` status `ready` deltaP `-4.4838` edge `-0.1278` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9016` n `116` status `ready` deltaP `-9.6325` edge `-0.0523` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0306` n `116` status `ready` deltaP `-15.0231` edge `-0.0592` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-3.6224` n `116` status `ready` deltaP `2.8496` edge `-0.3012` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.7022` n `116` status `ready` deltaP `-0.425` edge `-0.2058` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.1917` n `116` status `ready` deltaP `-7.0542` edge `-0.0784` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
