# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T19:52:34.417428+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3966`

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

- `market_context_high->unknown_4h` score `987.8207` n `51` status `ready` deltaP `3.6585` edge `82.294` maxDD `0.0`
- `market_context_high->unknown_1h` score `240.4239` n `51` status `ready` deltaP `3.264` edge `20.0222` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `65.4259` n `51` status `ready` deltaP `67.0139` edge `5.0054` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.4466` n `51` status `ready` deltaP `64.7569` edge `4.3555` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2124` n `51` status `ready` deltaP `36.2847` edge `2.0258` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.9571` n `51` status `ready` deltaP `51.7815` edge `1.7932` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.9275` n `51` status `ready` deltaP `47.4923` edge `1.4018` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7931` n `51` status `ready` deltaP `33.7937` edge `0.452` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1533` n `51` status `ready` deltaP `40.8803` edge `0.6087` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.7812` n `51` status `ready` deltaP `36.8056` edge `0.2364` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.0439` n `51` status `ready` deltaP `11.3391` edge `0.3068` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8242` n `51` status `ready` deltaP `18.2389` edge `0.0581` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5813` n `51` status `ready` deltaP `8.031` edge `0.2457` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.6018` n `51` status `ready` deltaP `7.4247` edge `0.0769` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3156` n `51` status `ready` deltaP `8.031` edge `0.0011` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.2643` n `31` status `ready` deltaP `7.0166` edge `0.0017` maxDD `-0.116`
- `news_risk_high->crypto_major_1h` score `0.1319` n `31` status `ready` deltaP `1.5984` edge `0.128` maxDD `-7.7401`
- `market_context_high->fx_4h` score `-0.3217` n `51` status `ready` deltaP `8.1241` edge `-0.0106` maxDD `-1.2965`
- `market_context_high->commodity_1h` score `-0.4866` n `51` status `ready` deltaP `-0.0969` edge `-0.0056` maxDD `-1.1581`
- `news_risk_high->fx_1h` score `-0.4977` n `31` status `ready` deltaP `-6.2005` edge `0.0032` maxDD `-0.0539`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
