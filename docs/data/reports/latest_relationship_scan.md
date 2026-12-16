# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T02:22:30.551028+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8559`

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

- `news_risk_high->unknown_4h` score `749.0441` n `39` status `ready` deltaP `2.0638` edge `62.4138` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `744.3529` n `48` status `ready` deltaP `4.8611` edge `61.997` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.5105` n `48` status `ready` deltaP `9.7561` edge `31.9775` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.4532` n `48` status `ready` deltaP `3.3683` edge `14.3557` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.9847` n `48` status `ready` deltaP `42.0139` edge `1.7013` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.9438` n `48` status `ready` deltaP `37.3264` edge `1.7453` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.1477` n `48` status `ready` deltaP `42.3611` edge `1.6172` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0811` n `39` status `ready` deltaP `44.9787` edge `0.3778` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3638` n `48` status `ready` deltaP `44.4444` edge `0.1595` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4686` n `48` status `ready` deltaP `22.5694` edge `0.2203` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3894` n `48` status `ready` deltaP `29.5223` edge `0.0236` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `1.9741` n `48` status `ready` deltaP `9.2479` edge `0.1893` maxDD `-3.5821`
- `market_context_high->metal_4h` score `1.9621` n `48` status `ready` deltaP `17.5305` edge `0.0689` maxDD `-0.1143`
- `market_context_high->fx_24h` score `1.8678` n `48` status `ready` deltaP `24.3056` edge `0.0308` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6151` n `48` status `ready` deltaP `15.2071` edge `0.0758` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6035` n `39` status `ready` deltaP `20.5754` edge `0.0306` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.9567` n `39` status `ready` deltaP `16.3188` edge `0.047` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9289` n `48` status `ready` deltaP `1.5752` edge `0.3741` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8457` n `39` status `ready` deltaP `15.4198` edge `0.0023` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.65` n `48` status `ready` deltaP `3.5061` edge `0.137` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
