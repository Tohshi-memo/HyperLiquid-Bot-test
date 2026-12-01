# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T09:52:27.797467+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8036`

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

- `market_context_high->unknown_4h` score `14.0906` n `116` status `ready` deltaP `0.8674` edge `1.1751` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.5408` n `92` status `ready` deltaP `25.6718` edge `0.0496` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3265` n `116` status `ready` deltaP `10.381` edge `0.001` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2264` n `116` status `ready` deltaP `6.5496` edge `-0.0017` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.3038` n `92` status `ready` deltaP `4.3176` edge `-0.0014` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5524` n `116` status `ready` deltaP `-1.6467` edge `-0.0037` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5746` n `116` status `ready` deltaP `-2.994` edge `-0.0025` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.7055` n `116` status `ready` deltaP `10.6602` edge `0.3156` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.7594` n `92` status `ready` deltaP `11.4508` edge `0.006` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9179` n `116` status `ready` deltaP `-6.5197` edge `-0.0115` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0042` n `116` status `ready` deltaP `-1.6777` edge `-0.0245` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.2756` n `116` status `ready` deltaP `0.3943` edge `0.0375` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5012` n `116` status `ready` deltaP `-12.2214` edge `0.0236` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6309` n `116` status `ready` deltaP `-5.3944` edge `0.0257` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.703` n `116` status `ready` deltaP `-7.1594` edge `0.0042` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.1946` n `116` status `ready` deltaP `-9.6878` edge `-0.0251` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-2.681` n `92` status `ready` deltaP `6.9218` edge `-0.2499` maxDD `-0.2397`
- `market_context_high->crypto_alt_1h` score `-2.7097` n `116` status `ready` deltaP `-7.8361` edge `-0.0388` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.5433` n `92` status `ready` deltaP `-7.3219` edge `-0.224` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.5241` n `116` status `ready` deltaP `-2.0237` edge `-0.0236` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
