# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T02:07:27.731025+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8078`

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

- `market_context_high->equity_24h` score `2.4067` n `92` status `ready` deltaP `12.3037` edge `0.1382` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.7209` n `92` status `ready` deltaP `20.4634` edge `0.016` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.578` n `92` status `ready` deltaP `9.6996` edge `0.0362` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3292` n `115` status `ready` deltaP `10.4777` edge `0.0007` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.368` n `111` status `ready` deltaP `4.2615` edge `-0.0046` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5427` n `115` status `ready` deltaP `-2.5306` edge `-0.0015` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.763` n `115` status `ready` deltaP `-4.4546` edge `-0.0054` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.7927` n `111` status `ready` deltaP `10.3178` edge `0.3067` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.8834` n `115` status `ready` deltaP `-2.0815` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.9033` n `115` status `ready` deltaP `-1.1768` edge `-0.0149` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.0039` n `111` status `ready` deltaP `0.7004` edge `0.0703` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-1.1368` n `92` status `ready` deltaP `6.0689` edge `-0.0065` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.599` n `115` status `ready` deltaP `-5.2603` edge `0.0289` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6675` n `111` status `ready` deltaP `-14.8649` edge `0.0199` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.7022` n `111` status `ready` deltaP `-7.6989` edge `0.0079` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.8489` n `111` status `ready` deltaP `-7.3254` edge `-0.0137` maxDD `-1.9901`
- `market_context_high->crypto_alt_1h` score `-2.6985` n `115` status `ready` deltaP `-7.7545` edge `-0.0379` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2452` n `92` status `ready` deltaP `-6.9746` edge `-0.1881` maxDD `-7.5166`
- `market_context_high->unknown_4h` score `-5.5431` n `111` status `ready` deltaP `1.5519` edge `-0.4656` maxDD `-0.2001`
- `market_context_high->crypto_alt_4h` score `-6.6993` n `111` status `ready` deltaP `-3.0983` edge `-0.0389` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
