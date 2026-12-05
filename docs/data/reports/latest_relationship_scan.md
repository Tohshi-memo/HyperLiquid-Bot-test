# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T20:07:31.064404+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4005`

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

- `market_context_high->unknown_4h` score `986.6915` n `51` status `ready` deltaP `3.6585` edge `82.1999` maxDD `0.0`
- `market_context_high->unknown_1h` score `240.4107` n `51` status `ready` deltaP `3.264` edge `20.0211` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `65.6618` n `51` status `ready` deltaP `67.1875` edge `5.0239` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.6536` n `51` status `ready` deltaP `64.9306` edge `4.3716` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2887` n `51` status `ready` deltaP `36.4583` edge `2.031` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.8923` n `51` status `ready` deltaP `51.7815` edge `1.7878` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.8675` n `51` status `ready` deltaP `47.4923` edge `1.3968` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7799` n `51` status `ready` deltaP `33.7937` edge `0.4509` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1647` n `51` status `ready` deltaP `41.0539` edge `0.609` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.8023` n `51` status `ready` deltaP `36.9792` edge `0.237` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.026` n `51` status `ready` deltaP `11.1894` edge `0.3055` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.823` n `51` status `ready` deltaP `18.2389` edge `0.058` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5634` n `51` status `ready` deltaP `7.8813` edge `0.2444` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `0.6064` n `32` status `ready` deltaP `3.1624` edge `0.1512` maxDD `-7.7401`
- `market_context_high->commodity_4h` score `0.6054` n `51` status `ready` deltaP `7.4247` edge `0.0772` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3275` n `51` status `ready` deltaP `8.1807` edge `0.0011` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.233` n `32` status `ready` deltaP `8.1774` edge `0.0018` maxDD `-0.116`
- `market_context_high->fx_4h` score `-0.3095` n `51` status `ready` deltaP `8.2766` edge `-0.0106` maxDD `-1.2965`
- `market_context_high->commodity_1h` score `-0.4788` n `51` status `ready` deltaP `0.0528` edge `-0.0056` maxDD `-1.1581`
- `news_risk_high->commodity_1h` score `-0.5014` n `32` status `ready` deltaP `-6.381` edge `0.001` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
