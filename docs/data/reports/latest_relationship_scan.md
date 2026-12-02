# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T19:07:28.998297+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8080`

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

- `market_context_high->unknown_4h` score `290.5874` n `116` status `ready` deltaP `0.8674` edge `24.2165` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6537` n `116` status `ready` deltaP `30.4538` edge `0.1938` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.399` n `116` status `ready` deltaP `11.5786` edge `0.0023` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0192` n `116` status `ready` deltaP `10.0557` edge `0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2283` n `116` status `ready` deltaP `17.6605` edge `0.0327` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.3692` n `116` status `ready` deltaP `10.8126` edge `0.3577` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.5795` n `116` status `ready` deltaP `0.7663` edge `-0.0007` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6521` n `116` status `ready` deltaP `-3.2934` edge `-0.0055` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6929` n `116` status `ready` deltaP `-4.9401` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->equity_24h` score `-0.7067` n `116` status `ready` deltaP `5.801` edge `-0.0779` maxDD `-0.2397`
- `market_context_high->metal_1h` score `-1.0192` n `116` status `ready` deltaP `-7.5676` edge `-0.0175` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3324` n `116` status `ready` deltaP `-4.0729` edge `-0.0506` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.4657` n `116` status `ready` deltaP `-4.0471` edge `0.0379` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4983` n `116` status `ready` deltaP `-11.6117` edge `0.0199` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1135` n `116` status `ready` deltaP `-14.0191` edge `-0.0027` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.305` n `116` status `ready` deltaP `-4.9411` edge `-0.0589` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.681` n `116` status `ready` deltaP `-8.7343` edge `-0.03` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8962` n `116` status `ready` deltaP `-15.0231` edge `-0.048` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4464` n `116` status `ready` deltaP `-0.0778` edge `-0.1868` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.006` n `116` status `ready` deltaP `-1.5864` edge `0.2579` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
