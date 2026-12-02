# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T12:52:25.023403+00:00`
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

- `market_context_high->unknown_4h` score `251.0856` n `116` status `ready` deltaP `0.7149` edge `20.9257` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5946` n `116` status `ready` deltaP `29.7594` edge `0.1935` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2557` n `116` status `ready` deltaP `9.0337` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2064` n `116` status `ready` deltaP `7.1594` edge `-0.0032` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2784` n `116` status `ready` deltaP `16.966` edge `0.0309` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6976` n `116` status `ready` deltaP `-4.7904` edge `-0.0063` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.716` n `116` status `ready` deltaP `-4.0419` edge `-0.0087` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.9066` n `116` status `ready` deltaP `-0.6226` edge `-0.0187` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.0138` n `116` status `ready` deltaP `-7.4179` edge `-0.0178` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.3201` n `116` status `ready` deltaP `7.9163` edge `0.2551` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.4026` n `116` status `ready` deltaP `-3.6238` edge `-0.0626` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.7102` n `116` status `ready` deltaP `-14.0507` edge `0.009` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7159` n `116` status `ready` deltaP `-5.2447` edge `0.0138` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1814` n `116` status `ready` deltaP `-14.0191` edge `-0.0114` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8617` n `116` status `ready` deltaP `-4.6362` edge `-0.1323` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9164` n `116` status `ready` deltaP `-9.7822` edge `-0.0532` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0608` n `116` status `ready` deltaP `-15.1756` edge `-0.0607` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-3.5041` n `116` status `ready` deltaP `3.0233` edge `-0.2925` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.6727` n `116` status `ready` deltaP `-0.2514` edge `-0.2045` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.2113` n `116` status `ready` deltaP `-7.2066` edge `-0.0799` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
