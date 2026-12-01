# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T16:22:33.088058+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7864`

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

- `market_context_high->unknown_4h` score `85.106` n `116` status `ready` deltaP `0.41` edge `7.0961` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.6783` n `92` status `ready` deltaP `27.0607` edge `0.0518` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4355` n `116` status `ready` deltaP `12.3271` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0991` n `116` status `ready` deltaP `8.6838` edge `0.0004` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.6342` n `116` status `ready` deltaP `-2.5449` edge `-0.0082` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6447` n `116` status `ready` deltaP `-4.0419` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8969` n `116` status `ready` deltaP `-5.9209` edge `-0.0128` maxDD `-1.0176`
- `market_context_high->fx_24h` score `-0.9285` n `92` status `ready` deltaP `8.4994` edge `0.004` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-1.011` n `116` status `ready` deltaP `9.1358` edge `0.2866` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.0345` n `92` status `ready` deltaP `-0.1963` edge `-0.0322` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2872` n `116` status `ready` deltaP `-3.1747` edge `-0.0508` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4956` n `116` status `ready` deltaP `-11.1544` edge `0.0172` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6995` n `116` status `ready` deltaP `-5.6938` edge `0.0189` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8372` n `116` status `ready` deltaP `-9.1411` edge `0.0002` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0198` n `116` status `ready` deltaP `-2.5021` edge `-0.0386` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4736` n `116` status `ready` deltaP `-11.0597` edge `-0.0392` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8876` n `116` status `ready` deltaP `-9.3331` edge `-0.0525` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.1705` n `92` status `ready` deltaP `-10.9677` edge `-0.2801` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.8923` n `116` status `ready` deltaP `-4.3103` edge `-0.0583` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.3813` n `92` status `ready` deltaP `2.4079` edge `-0.6115` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
