# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T12:37:25.120417+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6771`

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

- `market_context_high->unknown_4h` score `264.9981` n `116` status `ready` deltaP `1.4771` edge `22.08` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.5407` n `116` status `ready` deltaP `37.7455` edge `0.2191` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.516` n `116` status `ready` deltaP `16.4691` edge `1.4865` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.2512` n `116` status `ready` deltaP `10.6621` edge `0.2195` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.8434` n `116` status `ready` deltaP `17.0626` edge `0.5997` maxDD `-24.836`
- `market_context_high->index_24h` score `0.6498` n `116` status `ready` deltaP `9.9677` edge `0.0404` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5033` n `116` status `ready` deltaP `13.5247` edge `0.0027` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1148` n `116` status `ready` deltaP `21.8272` edge `0.0489` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0432` n `116` status `ready` deltaP `10.9703` edge `0.0034` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3126` n `116` status `ready` deltaP `2.2455` edge `0.0011` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6368` n `116` status `ready` deltaP `-4.3413` edge `-0.0015` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6995` n `116` status `ready` deltaP `1.3421` edge `0.1002` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8494` n `116` status `ready` deltaP `-5.7712` edge `-0.0077` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8776` n `116` status `ready` deltaP `-2.4653` edge `0.0385` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0562` n `116` status `ready` deltaP `-3.4379` edge `-0.0197` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.3453` n `116` status `ready` deltaP `-2.807` edge `0.0494` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9675` n `116` status `ready` deltaP `-12.9521` edge `0.0089` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1385` n `116` status `ready` deltaP `-5.1415` edge `0.0156` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.4537` n `116` status `ready` deltaP `-14.2609` edge `-0.0162` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.9709` n `116` status `ready` deltaP `0.6166` edge `-0.1518` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
