# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T05:07:27.789721+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7942`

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

- `market_context_high->commodity_24h` score `1.0868` n `92` status `ready` deltaP `22.5468` edge `0.0326` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3258` n `116` status `ready` deltaP `10.381` edge `0.0009` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.3177` n `92` status `ready` deltaP `10.2204` edge `-0.022` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.2133` n `92` status `ready` deltaP `7.6162` edge `0.0197` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2754` n `115` status `ready` deltaP `5.8324` edge `-0.0032` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.4936` n `116` status `ready` deltaP `-1.6467` edge `-0.0011` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.5121` n `115` status `ready` deltaP `11.185` edge `0.3369` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.6046` n `116` status `ready` deltaP `-2.3952` edge `-0.0054` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8315` n `116` status `ready` deltaP `-5.3221` edge `-0.0084` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8421` n `116` status `ready` deltaP `-0.4801` edge `-0.0117` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-0.9211` n `115` status `ready` deltaP `0.9266` edge `0.0794` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-0.9739` n `92` status `ready` deltaP `8.1522` edge `0.0005` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.5062` n `116` status `ready` deltaP `-4.4962` edge `0.0357` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5638` n `115` status `ready` deltaP `-13.066` edge `0.0212` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6514` n `115` status `ready` deltaP `-7.0069` edge `0.0098` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9831` n `115` status `ready` deltaP `-8.0633` edge `-0.0183` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5796` n `116` status `ready` deltaP `-6.9379` edge `-0.0281` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.3217` n `92` status `ready` deltaP `-6.9746` edge `-0.1979` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.2139` n `115` status `ready` deltaP `-1.4289` edge `0.0122` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.0649` n `92` status `ready` deltaP `-16.5082` edge `-0.2912` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
